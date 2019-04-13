## Overview
1. Create a clone of Robert Nelson's (BBB Kernel Maintenance) ti-linux repos and checkout the appropriate kernel branch.
2. Compile kernel using either build_kernel (builds kernel files) or build_deb (builds kernel files as debian packages) scripts. 
3. Live boot the BBB with a functioning debian image.
4. Copy the kernel files or debian packages (generated in step 2) on the live booted BBB. 
5. Install the kernel files on to the SD card image (used for livebooting).
6. Flash the BBB with the modified image on the SD card.

