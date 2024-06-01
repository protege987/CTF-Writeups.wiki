## Filing-problem

We got this memo from the supe but it has some serious issues. Can you figure it out?
Author: nord

VM: Flarevm

Tools: Firefox, strings

We were given a file with no extension. Downloaded the file and uses strings command to learn more about it

`string memo`

![Clipboard_2024-05-18-10-26-44](https://github.com/protege987/CTF-Writeups/assets/16273220/6824a8b3-bf57-47a4-abd6-48d007025e4a)

Now that we know it is a PDF file we can rename it to memo.pdf

![Clipboard_2024-05-18-10-27-13](https://github.com/protege987/CTF-Writeups/assets/16273220/47a92fb6-26d4-4813-8175-b60a187909ed)

Although we can view the file it would not open with Adobe reader or Foxit reader. I used firefox to view the file

![Clipboard_2024-05-18-10-28-04](https://github.com/protege987/CTF-Writeups/assets/16273220/ada4a4d2-30cc-46a2-a571-521509999878)

I noticed there are redacted sections on the PDF but there were three parts I could click on

Part 1

![Clipboard_2024-05-18-10-58-08](https://github.com/protege987/CTF-Writeups/assets/16273220/eb3024d7-0e0f-4cec-8a36-82b726faa7ba)

Part 2

![Clipboard_2024-05-18-10-58-30](https://github.com/protege987/CTF-Writeups/assets/16273220/539263db-f205-429f-bbb9-b89791397325)

Part 3

![Clipboard_2024-05-18-10-58-46](https://github.com/protege987/CTF-Writeups/assets/16273220/b48b695d-9c49-4c31-8cc9-647620021ede)

I then tried to copy all the text on the document and paste it into a notepad.

For some reason I could not highlight text at first and had to refresh. Most likely just an issue with my vm.

This is the Copied text

_TLP: RED_
_Tuesday, March 26, 2024_
_Memo_
_Subject: Redacting Information in TLP:RED Correspondence_
_• Understand TLP Designations: Familiarize yourself with the TLP designations and their_
_implications. TLP: RED materials are strictly limited to individuals with a need-to-know_
_and should never be shared beyond that scope._
_• Exercise Caution: Exercise caution when handling TLP: RED information. Be vigilant in_
_identifying sensitive details that need to be redacted before sharing the information with_
_others._
_• Use Proper Redaction Techniques: Utilize appropriate tools and techniques to redact_
_sensitive information effectively. Ensure that redacted content cannot be retrieved or_
_deciphered by unauthorized individuals._
_• Double-Check Before Sharing: Before disseminating any TLP: RED correspondence,_
_double-check to ensure that all sensitive information has been properly redacted. Take the_
_time to review the document thoroughly to avoid any oversights._
_• Report Suspected Breaches: If you suspect a breach or mishandling of TLP: RED_
_information, report it immediately to the appropriate authorities for investigation and_
_remediation._
_Thank you for your attention to this matter. If you have any questions or concerns regarding_
_redaction procedures or , please do not hesitate to reach out to me or the_
_designated security personnel._

_C1{c0rrup7ion_4nd_r3dac7tion}_