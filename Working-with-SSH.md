### Connection to remote machine via SSH

1. Start the terminal

2. ssh REMOTE_ADDRESS -l USER_NAME

You will be asked to print USER_NAME's password.

To stop connection print _exit_ in terminal.

***

### Copying files from local machine to remote machine via SSH 

scp  FILE_NAME  REMOTE_USER_NAME@REMOTE_ADDRESS:PATH

**Example**. Here's how you can copy local file _my_file.txt_ to remote address 192.168.1.1. with user _admin_ so that it will be copied to folder _test1/test2_ and named _newfile.txt_:

scp my_file.txt admin@192.168.1.1:test1/test2/newfile.txt

To copy folder add -r flag.