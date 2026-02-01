Git Learning documentation 


I launched WSL;Ubuntu in Visual Studio code and :
Installed the git package using "sudo apt-get install git"
Created a directory called git. 
Then ran the following commands in the screenshot below: 







<img width="874" height="41" alt="image" src="https://github.com/user-attachments/assets/8cc5bfa3-8a31-4e2d-97a2-33413480ef74" />








I then ran this command to generate the public and private key:  ssh-keygen -t ed25519 -C "nashussaincoderco@gmail.com" -f ~/.ssh/coderco_demo







<img width="1081" height="212" alt="image" src="https://github.com/user-attachments/assets/d82c063a-2d61-42a3-9ab3-3820084e9706" />














<img width="1667" height="1024" alt="image" src="https://github.com/user-attachments/assets/3271fbbb-a346-46df-b02f-8a5f3b4d27d5" />







## My Private, Public keys and Passphrase  

Private key: ran command; cat ~/.ssh/coderco_demo.pub
-----BEGIN OPENSSH PRIVATE KEY-----
b3BlbnNzaC1rZXktdjEAAAAACmFlczI1Ni1jdHIAAAAGYmNyeXB0AAAAGAAAABDV+/ZYPC
jFH/sd0mKPL/2fAAAAGAAAAAEAAAAzAAAAC3NzaC1lZDI1NTE5AAAAID2spULTA1Fb7cs0
+enxmofQtkTemjf3V+OkISODF51RAAAAoGeEqD4aKtxerJ1zjlAcXfx2jayJuCFzIXiNq5
BNAggJxLNlLAUgewrdCWW8IR4r5sX2IZV+cTaEb3NGMGm29cMVKO61+8zhQv0STWgnKK31
pB+iyKj1Ov8I9BYp6vm+TSWbI9nCGZGPxPu03Rm5iRoyvucXUGq7JDgef0U73e9rwRXTTC
493pgvivMsFvWnI8TUTgSnJ9ZTMw9PxdLkgFA=
-----END OPENSSH PRIVATE KEY-----


Public key: ran command; cat ~/.ssh/coderco_demo
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAID2spULTA1Fb7cs0+enxmofQtkTemjf3V+OkISODF51R nashussaincoderco@gmail.com



My Passphrase is: CoderCo









## Verifying my login through SSH
### Commands used: 
* eval $(ssh-agent -s)
* ssh-add ~/.ssh/coderco_demo
* sudo ssh -T git@github.com
* 











<img width="779" height="110" alt="image" src="https://github.com/user-attachments/assets/6a34585a-ac44-44f6-8717-f41aea41d47b" />












<img width="1004" height="80" alt="image" src="https://github.com/user-attachments/assets/dce6a8c6-9f9b-4503-bb41-05850f2f36df" />








## New Repository and First repository push





<img width="764" height="577" alt="image" src="https://github.com/user-attachments/assets/9e941da7-24c3-4f65-8fd6-bf63941d6d71" />













<img width="752" height="790" alt="image" src="https://github.com/user-attachments/assets/bf65e00e-74bb-4e1a-8d0e-7ad829b637df" />











<img width="1167" height="629" alt="image" src="https://github.com/user-attachments/assets/76544b50-5682-4264-8aff-268808176f31" />















<img width="762" height="725" alt="image" src="https://github.com/user-attachments/assets/3b79fdc8-b621-4a48-929b-d4dd714e7290" />














<img width="567" height="200" alt="image" src="https://github.com/user-attachments/assets/8d4b89bc-13e6-48e5-8f4b-5f130b35a494" />














## Branching & Merging 









<img width="895" height="851" alt="image" src="https://github.com/user-attachments/assets/ac44b54f-8922-4c9c-a54c-8b7b6b49605f" />












<img width="817" height="828" alt="image" src="https://github.com/user-attachments/assets/9d5a965b-bb94-4d10-8b68-4f28d3ecec4e" />















<img width="1219" height="702" alt="image" src="https://github.com/user-attachments/assets/cd76f9a0-77bd-4fde-8cd5-88793d845160" />
















<img width="1274" height="500" alt="image" src="https://github.com/user-attachments/assets/2c776a53-5269-4062-a505-47cc95fdb6d0" />
















<img width="642" height="181" alt="image" src="https://github.com/user-attachments/assets/de59533e-85d5-4b90-ace6-c5cc0cc0b243" />












## Git Workflow 
How git works in a real team. Creating a feature branch, a commit, a Push repository, 














<img width="855" height="675" alt="image" src="https://github.com/user-attachments/assets/1ce9c29c-a6d3-4354-b418-8637d6da85f1" />
















<img width="945" height="521" alt="image" src="https://github.com/user-attachments/assets/cf73e89b-763f-492a-81e3-a3b7866cc271" />







## Undoing changes in git 









<img width="716" height="598" alt="image" src="https://github.com/user-attachments/assets/39b090d2-da92-42a1-93c4-920e3401e315" />













<img width="730" height="763" alt="image" src="https://github.com/user-attachments/assets/95d1c20e-0f2e-45be-a328-6186c5248fb7" />














<img width="688" height="626" alt="image" src="https://github.com/user-attachments/assets/8192cc20-3f8d-4e7c-a414-6644044adf38" />













<img width="720" height="569" alt="image" src="https://github.com/user-attachments/assets/75d57453-7429-4d6a-98cc-ffd093a18a0d" />













<img width="730" height="725" alt="image" src="https://github.com/user-attachments/assets/eb81aea6-8168-40a4-a278-e9d26601df48" />














<img width="767" height="805" alt="image" src="https://github.com/user-attachments/assets/94e01257-8951-416d-9cd2-d5cb76e49161" />














<img width="909" height="831" alt="image" src="https://github.com/user-attachments/assets/f3ede563-2b5e-4b85-8b24-4b7c05122a7d" />















<img width="742" height="658" alt="image" src="https://github.com/user-attachments/assets/df125e9d-e81c-4e12-8981-9cf51e65fcbd" />















<img width="670" height="348" alt="image" src="https://github.com/user-attachments/assets/8a646bd9-8ebe-4f10-8bc0-a6d60063a7da" />
















<img width="948" height="743" alt="image" src="https://github.com/user-attachments/assets/663c7767-b67a-46d7-ac38-5e40c7608515" />















## Git stash 










<img width="853" height="620" alt="image" src="https://github.com/user-attachments/assets/0b71c3c7-1626-4721-b8be-a5d3cb39686f" />
















<img width="672" height="829" alt="image" src="https://github.com/user-attachments/assets/9d1ed906-d93e-40c1-b1cf-174629a6333f" />

















<img width="763" height="593" alt="image" src="https://github.com/user-attachments/assets/11a74c15-d20a-44d7-a20d-1dfce46ebeb1" />




























