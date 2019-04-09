1. Upload previously created and compiled for armhf architecture `testcross` to BBB.
* `ls` into the file directory the compiled program is located.
* Issue the following commands:
   * `user@debian:~/Desktop$ sftp root@192.168.7.2`
   * `sftp> put testcross`
   * `sftp> bye`
2. To run ssh into the device and try and run `testcross`
* `ssh root@192.168.7.2`
* `./testcross`
* to end ssh session issue: `ctrl + d`