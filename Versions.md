
For the ev3dev2simulator it is recommended to have the python3 ev3dev2 library version '2.0.0beta5' installed.



You can verify versions also by logging into the ev3 with ssh:
   

    $ ssh robot@192.168.0.1 # password: maker


    robot@ev3dev:~$ printf "\n\nrelease version(contains orig. name of imagefile)\n---------------------------------------\n"; cat /etc/*rel* ;\
    > printf "\n\nversion of the python ev3dev2 library\n---------------------------------------\n";cat /usr/lib/python3/dist-packages/ev3dev2/version.py ;


    release version(contains orig. name of imagefile)
    ---------------------------------------
    ev3dev-stretch-ev3-generic-2019-10-23
    PRETTY_NAME="ev3dev-stretch"
    NAME="ev3dev-stretch"
    ID=ev3dev
    ID_LIKE=debian
    HOME_URL="http://www.ev3dev.org"
    SUPPORT_URL="http://www.ev3dev.org/support"
    BUG_REPORT_URL="https://github.com/ev3dev/ev3dev/issues"


    version of the python ev3dev2 library
    ---------------------------------------
    __version__ = '2.0.0beta5'robot@ev3dev:~$ printf "\n\nkernel version(contains ev3dev os version)\n---------------------------------------\n"; uname -a ; printf "\n\nrelease version(gefile)\n---------------------------------------\n"; cat /etc/*rel* ;printf "\n\nversion of the python ev3dev2 library\n---------------------------------------\n";cat /usr/lib/python3/dist-packages/ev3dev2/version.py; printf "\n\n" ;


    kernel version(contains ev3dev os version)
    ---------------------------------------
    Linux ev3dev 4.14.117-ev3dev-2.3.4-ev3 #1 PREEMPT Thu May 9 15:13:01 CDT 2019 armv5tejl GNU/Linux


    release version(contains orig. name of imagefile)
    ---------------------------------------
    ev3dev-stretch-ev3-generic-2019-10-23
    PRETTY_NAME="ev3dev-stretch"
    NAME="ev3dev-stretch"
    ID=ev3dev
    ID_LIKE=debian
    HOME_URL="http://www.ev3dev.org"
    SUPPORT_URL="http://www.ev3dev.org/support"
    BUG_REPORT_URL="https://github.com/ev3dev/ev3dev/issues"


    version of the python ev3dev2 library
    ---------------------------------------
    __version__ = '2.0.0beta5'