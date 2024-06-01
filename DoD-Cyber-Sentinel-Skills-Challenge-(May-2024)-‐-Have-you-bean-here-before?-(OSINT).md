## Have you bean here before?

150

Our target has been out and about, enjoying their (unwelcome) stay in the US. They have just posted this picture. Think you can nail down where they are and submit the MAC address of the WiFi they are likely on?

Flag Format: C1{MAC} or C1{STREET_ADDR_NUMBER}

Note: If it were 123 Apple Road, it would be C1{123}

![image](https://github.com/protege987/CTF-Writeups/assets/16273220/bd9f08bd-bf55-44cf-a3b8-4632d29db533)

For this one I was only able to find the location but not the mac address. They updated it to allow for either answer

First I search google images, yandex and tineye but was not able to find anything

I used `exiftool pic.jpg -v > photo_metadata.txt`
to save the contents but didn't find anything too interesting

I saw the cup had the name Paul, I know this is in the US and it is a coffee shop 
I searched google for paul coffee cheese danish croissant

and looked at the first site

![Clipboard_2024-05-18-15-37-58](https://github.com/protege987/CTF-Writeups/assets/16273220/2d4f6be0-f37d-4682-890a-3f286fc910bc)

From here I went to locations and searched all the locations
looked through the pictures on (google maps, facebook, instagram)

From the pictures they were close enough to the source picture but could not find the wifi/mac address.

Came back to this later found they updated the challenge and tried the street addresses I found

C1{1275}