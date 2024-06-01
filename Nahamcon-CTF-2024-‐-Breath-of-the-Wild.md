Author: @JohnHammond

I got a sweet desktop background for my favorite video game, but now I want more! Problem is, I forget where I downloaded it from... can you help me remember where I got this old one?

Here's a backup of all my wallpapers. For security, I set the drive password to be videogames.

Download the file(s) below. Note, this is a 50MB compressed archive download, and 100MB uncompressed.

Download the file and unzipped with 7 zip

![Clipboard_2024-05-24-11-21-16](https://github.com/protege987/CTF-Writeups/assets/16273220/41a159c5-d7eb-4994-97b1-63faa54818b2)

## Process:

Then ran strings and both files created text documents for them

Learned the img was fat32 but the 1 file was blank at least from the strings

![Clipboard_2024-05-24-11-22-48](https://github.com/protege987/CTF-Writeups/assets/16273220/5a262273-e1c6-4db8-a2c9-3bdfdc3622d4)

afterwards mounted the img file with Arsenal Image mounter

![Clipboard_2024-05-24-11-23-29](https://github.com/protege987/CTF-Writeups/assets/16273220/9421d1b7-952e-41ed-83cb-370db0eebfd0)

Did have to install bitlocker on my vm to unlock the drive
password was provided in the challenge

From there looked at the file to see all the pictures

![Clipboard_2024-05-24-11-25-18](https://github.com/protege987/CTF-Writeups/assets/16273220/14f1619c-0d77-4e8e-a59a-f5e819743179)

94 of them

Used kape to generate files based on the mounted img

![Clipboard_2024-05-24-11-26-55](https://github.com/protege987/CTF-Writeups/assets/16273220/c671e098-a627-4b39-9df6-40e547846896)

Files created from kapetriage option

![Clipboard_2024-05-24-11-28-30](https://github.com/protege987/CTF-Writeups/assets/16273220/60c7cb1f-bcbd-4a27-85e7-bad0bc8736c5)

Ran -f C:\Users\Administrator\Desktop\kape_output\E\$MFT --de 0
to see what could be learned

after which I created a CSV file to look more in depth

`.\MFTECmd.exe -f 'C:\Users\Administrator\Desktop\kape_output\E\$MFT' --csv 'C:\Users\Administrator\Desktop\kape_output\E\analysis\' --csvf MFT.csv`

Open with any csv reader. I used timeline explorer

Under "Zone Id contents" found the urls

![Clipboard_2024-05-24-11-38-26](https://github.com/protege987/CTF-Writeups/assets/16273220/6a837c93-236e-499c-9512-2908c59bbca7)

copied the odd url and used cyberchef magic option
to see it code be decode with 
URL decode
From html entity

![Clipboard_2024-05-24-11-39-26](https://github.com/protege987/CTF-Writeups/assets/16273220/17f1c7a1-74f5-40d1-b2ce-701deb159bd9)

&#102;&%23108;&%2397;&%23103;&%23123;&%2356;&%2351;&%23102;&%2350;&%2398;&%2348;&%2397;&%2356;&%2399;&%23101;&%2351;&%2357;&%23102;&%2350;&%23101;&%2353;&%2398;&%2397;&%2349;&%23100;&%2354;&%2399;&%2355;&%2348;&%23101;&%2357;&%2355;&%23102;&%2350;&%2357;&%2349;&%23101;&%23125;


flag{83f2b0a8ce39f2e5ba1d6c70e97f291e}
