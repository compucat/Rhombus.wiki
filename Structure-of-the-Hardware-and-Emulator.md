When writing this, I've had to take Linus "LFT" Akesson's description of the Parallelogram hardware and interpret this into how best (in my limited knowledge) to write it into an emulator.

#Hardware
The original hardware consisted (on the outside) of an FPGA, 2 megabytes of RAM, a boot microcontroller (and SD card for holding the FPGA image), and video/audio DACs. 

Inside the FPGA, LFT implemented a custom CPU that accesses the first 128 MB of RAM through a 16 KB cache for speed. This also provided a space to store the demo ROM, as the contents of RAM are randomized, but the cache will have a preset value as it is inside the FPGA. The CPU's has 8 output and 6 input ports to interface with the FM synthesizer, VGA subsystem, and blitter. The blitter is comprised of 10 identical pixel shaders, which are loaded with code by the CPU and output one pixel each. When writing to RAM, these bypass the cache (as the VGA output system reads directly from RAM). However, to speed up reads of commonly used data (such as sine tables, etc.), the cache is used.

##VGA output
This is handled by a frontend and backend approach. The frontend reads from one of 3 CPU-selected framebuffers into a FIFO every frame, where the backend can access it and output it over VGA. This allows the backend to run independently of the CPU, eliminating potential bottlenecks.

#Emulation
To simplify the emulator, I've opted to eliminate the cache and prewrite the 16k binary where it would be written back to anyway as the cache is used for other memory spaces. This makes some of the CPU's tasks useless, such as invalidating the cache to make shader output visible. However, it makes things much simpler to write.

##Video output
There's no point in emulating the FIFO, etc, so I've opted for a solution in SDL that makes things much simpler. When the video backend's "draw frame" function is called, the backend will access the CPU output ports to determine which framebuffer to read from and copy each pixel to a second framebuffer for output.

###SDL 1.2 implementation
In SDL, I create two surfaces: the "screen" for output to a window and the "buffer" for the incoming framebuffer data. After copying from the emulated CPU's framebuffer to the SDL "buffer", I then use a custom scaling function to scale the QVGA (320x240) buffer to the window's output resolution, which can be arbitrary. (Resizable windows are not yet supported.) The scaler is a bit messy and is probably a bottleneck, but it's the only way I could think of to feasibly do this without switching everything over to SDL 2.0. It operates by iterating through each pixel in the output window, reading the appropriate pixel from the input buffer, and placing it in the output. Due to certain limitations, this involved casting two integers as floats, dividing them, multiplying by another float, and re-casting them all as integers. Without casting, due to rounding, division will result in 0 instead of a value between 0 and 1, effectively minimizing the image to a single pixel in the upper-left-hand corner of the output. The final multiplication must be performed before the cast to an int in order to obtain the desired value instead of a flat 0.