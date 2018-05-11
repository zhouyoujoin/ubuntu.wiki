I'm used to login linux with bash, but sometimes the default login shell is dash on ubuntu, the two methods below take me out of this embarrassment.

# Method 1: define the login shell using '-s /bin/bash' option when creating the account.
  
    useradd -m ACCOUNT -s /bin/bash

# Method 2: change '/etc/passwd' file if you have the root privilege, here is an example:
  
    zhouyoujoin:x:1001:1001:,,,:/home/zhouyoujun:/bin/bash


  

