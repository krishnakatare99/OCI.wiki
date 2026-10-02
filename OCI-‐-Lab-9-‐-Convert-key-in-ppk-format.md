# Convert key in ppk format

We convert an OCI PEM key to PPK format when using PuTTY because PPK is PuTTY's private-key format. PuTTY uses the private key to authenticate securely when connecting to the OCI instance through SSH.

If you have an OCI .pem private key and need to convert it to .ppk format for PuTTY, use PuTTYgen.


**Steps to convert using PuTTYgen.**

**Step 1 - open Puttygen application**
<img width="592" height="470" alt="image" src="https://github.com/user-attachments/assets/e902488c-f59b-4f14-925e-7eff574460fd" />

Step 2 - On the PuTTYgen application home page click on Load
<img width="606" height="468" alt="image" src="https://github.com/user-attachments/assets/06ea1f25-f345-4f3b-b584-c651d87f4577" />


Step 3 - Select file type as All Files (.) and select path to the private key

<img width="644" height="92" alt="image" src="https://github.com/user-attachments/assets/f7476f8b-13dd-4317-a23a-f13365cbbefd" />

Step 4 - Select the private key, which is shown in .key extension and click Open

<img width="273" height="170" alt="image" src="https://github.com/user-attachments/assets/4d95b5fc-4160-487a-b838-d65d450ef91c" />

Step 5 - A Notice pop-up will appear; click OK
<img width="318" height="173" alt="image" src="https://github.com/user-attachments/assets/dfc24678-a9c7-438c-8b4b-535969322522" />

Step 6 - In the action panel, click on Save private key

<img width="567" height="199" alt="image" src="https://github.com/user-attachments/assets/ec76a2e7-89e4-40bb-a9c2-9928fcfaab88" />


Step 7 - A Warning pop-up will appear click Yes
<img width="285" height="159" alt="image" src="https://github.com/user-attachments/assets/985926ba-1786-4dc9-9958-6de9df823548" />

Step 8 - To save enter file name without extension and click Save
<img width="1526" height="186" alt="image" src="https://github.com/user-attachments/assets/3a5e5139-8a1e-401e-ab07-717b1681ea4f" />
