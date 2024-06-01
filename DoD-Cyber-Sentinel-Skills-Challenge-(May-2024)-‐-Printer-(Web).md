## Printer

Points: 150

I have been trying to access the control panel for my multifunction printer but haven't had any luck remembering the password. Can you help me log-in?
Author: Tsuto

VM: Kali

Tools used: Burpsuite 

## Steps

Went to website and tried various random password none worked

Then opened burpsuite and opened it browser

![Clipboard_2024-05-18-13-45-26](https://github.com/protege987/CTF-Writeups/assets/16273220/c8a46ee2-7606-473a-9506-b4c2f51b33d3)

Then used `dirbuster&` in terminal

Configured to use the given website

**200 threads > Go faster**

used the following wordlist

`/usr/share/dirbuster/wordlists/directory-list-lowercase-2-3-medium.txt`

**File extensions** > `php, html, txt, bak, zip`

Ran this for a couple minutes and viewed the results. Scan was still running

![Clipboard_2024-05-18-13-48-40](https://github.com/protege987/CTF-Writeups/assets/16273220/a2cc1556-81f3-4a13-aa56-883e93bb7d81)

Went to the option `/notes.txt`

![Clipboard_2024-05-18-13-49-08](https://github.com/protege987/CTF-Writeups/assets/16273220/5a66b2be-c68a-44df-adc6-96311a5982af)

TODO: Finish implementing user database. Dev password is 'fAES5I64X1EL'.

Using that password I was able to login

## NOTE:
TURN OFF INTERCEPT 

yes I spent a good 20 minutes wondering why burp showed me successful and the website not doing anything
Forgot to get screenshot of burp showing this part.

Once intercept is off you can login with the password and see the following:

![Clipboard_2024-05-18-14-09-13](https://github.com/protege987/CTF-Writeups/assets/16273220/5eba28d7-cec4-42ba-ae07-dd863896db6e)

Firmware Version  7.0.123r2

IP Address	  192.168.0.230

Comment	          C1{pr1nt1ng_fl4g5}

