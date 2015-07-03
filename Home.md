Welcome to the ip-messenger wiki!

The python file needs to read five files. These files must be located in
the same path as ip_messenger.py. Each one contains the value of a
variable which is taking into account by ip_messenger.py.

The five files are:
* _user_mail_: This file contains the e-mail that will send the ip
address.
* _user_psw_: This file contains the password of the e-mail that will send
the ip address.
* _mail_to_: This file contains the e-mail that will receive the ip
address.
* _period_: This file contains how often (in seconds) does the script
check if the ip has changed.
* _public_ip_: The last public ip read by the script.

The script is in standby mode during the while indicated in the period
file. When the script wakes up:

1. It reads these five files, storing the five variables in a
dictionary.
2. It reads the ip of the network and compares it with the last ip
registered in public_ip file.

    2.1. If the ip is not changed, the code will do nothing.

    2.2. If the ip is changed, the code will the ip to the mail indicated in
         mail_to from the account registered in user_mail with its password,
         user_psw.

3. The script goes in to standby mode during the period time, and so on.
   For this script there were used three python libraries:
   * _requests_: To check the current ip address.
   * _smtplib_: To send the mail.
   * _time_: To put the script in to standby mode.

This script is designed to be run in the system background, and to be
launched on OS start-up.

The reason why it was decided to put the variables in different files
was because it makes more flexible the application than integrating
these variables in the script.  It allows to change every file/variable
without taking to reboot the system. Linux commands like “echo” and
“cat” are quite a few handy to modify the values of these files.  If you
change the period, user mail or any file, the next time the script wakes
up it will read these files, with the new values, and it will take these
into account.