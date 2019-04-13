Newer instructions are being added here https://wiki.linuxfoundation.org/realtime/documentation/howto/tools/rt-tests

* Download the rt-test files from https://mirrors.edge.kernel.org/pub/linux/utils/rt-tests/
* Extract them into a folder. 
* Run `make all`. Run 'make NUMA=0' if you encounter errors with the former. 
* 'sudo ./cyclictest' while in the working folder will start the cyclic test.