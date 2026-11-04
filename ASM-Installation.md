# ASM (ASM stands for Automatic Storage Management)

ASM is an Oracle feature used to manage database storage automatically.

ASM manages how Oracle database files are stored, organized and protected on disks

>step by step

# Oracle ASM installation steps

1. Install Oracle VirtualBox

Create a Linux virtual machine (Oracle Linux).

<img width="773" height="707" alt="Screenshot 2026-10-29 105506" src="https://github.com/user-attachments/assets/02dec886-f87c-4323-bcb3-f6779f277846" />

<img width="741" height="652" alt="Screenshot 2026-10-29 105535" src="https://github.com/user-attachments/assets/dc396ac7-182b-4cf2-b225-ecd9d2a60dbf" />

<img width="795" height="657" alt="Screenshot 2026-10-29 113330" src="https://github.com/user-attachments/assets/9cb9bb33-8708-4eba-ad60-6e54b72b5373" />

<img width="518" height="461" alt="Screenshot 2026-10-29 124646" src="https://github.com/user-attachments/assets/3e23ed5b-d17d-44e7-a4fd-c083cb4053ce" />


# 1  **Prerequisites for ASM** 
2   Configure Oracle ASM
3    Install Grid Software	
4    Configure ASM Diskgroups
5    Install Oracle Software
6   DBCA Create Database on ASM

##Root

> ping google.com


<img width="778" height="398" alt="Screenshot 2026-10-29 135416" src="https://github.com/user-attachments/assets/f3a12d05-8d68-4ef6-98c9-b66cb2e188a5" />

yum install -y oracle-database-preinstall-19c
yum -y install oracleasm*
yum -y install kmod-oracleasm*





<img width="927" height="267" alt="image" src="https://github.com/user-attachments/assets/858e540b-9a11-4ad2-970a-cac88d9596e5" />

<img width="671" height="107" alt="image" src="https://github.com/user-attachments/assets/635112c8-6a85-434b-94ab-b949c8a036b2" />


<img width="652" height="102" alt="image" src="https://github.com/user-attachments/assets/ab6ee2b9-94ed-4f6e-9d16-e1a08d8b1e6a" />



<img width="692" height="272" alt="image" src="https://github.com/user-attachments/assets/205c3fde-53a8-4f8e-a6fe-0db8e9ac8277" />
<img width="1075" height="612" alt="image" src="https://github.com/user-attachments/assets/f6b890c6-1188-460c-8f66-402637215167" />
disk create
<img width="1080" height="822" alt="image" src="https://github.com/user-attachments/assets/a95df873-f6b5-482b-a96c-8e2c6c90998d" />
<img width="905" height="662" alt="image" src="https://github.com/user-attachments/assets/5837e6fe-b412-42e0-8203-0342de174610" />

unzip
<img width="1146" height="790" alt="image" src="https://github.com/user-attachments/assets/cb677c5e-3d84-4e52-8069-736150c1fbda" />

partion
<img width="725" height="595" alt="image" src="https://github.com/user-attachments/assets/e8215510-3242-497e-9ec3-0fb199a289e3" />
<img width="761" height="647" alt="image" src="https://github.com/user-attachments/assets/c0336e3a-e798-439d-bb94-a573ae418eaa" />

<img width="866" height="560" alt="image" src="https://github.com/user-attachments/assets/e41add7b-a571-4a30-a39a-ca89b6bae6d2" />
create two disk group DATA and FRA
<img width="697" height="142" alt="image" src="https://github.com/user-attachments/assets/0349367c-867a-41ec-ad91-87f8ef295b7c" />

<img width="485" height="152" alt="image" src="https://github.com/user-attachments/assets/14538955-8cdb-4d02-b2fd-e7cf81c65e69" />

login to grid user
go to grid home

run gridsetup
<img width="705" height="467" alt="image" src="https://github.com/user-attachments/assets/3a0bf320-63d6-4144-bab5-01c229a3a371" />

after that


<img width="836" height="612" alt="image" src="https://github.com/user-attachments/assets/1a2c0219-c9fe-4f34-ba16-68274751d4a4" />
<img width="807" height="607" alt="image" src="https://github.com/user-attachments/assets/e866c36e-3faa-4a65-90ae-35a3de6045a7" />
<img width="812" height="607" alt="image" src="https://github.com/user-attachments/assets/26c73f7b-61c7-4266-b971-63c15ad2abcc" />

grid install

<img width="802" height="616" alt="image" src="https://github.com/user-attachments/assets/9b16cfc7-a432-4abc-af88-35b6e1021511" />


run two script

<img width="706" height="212" alt="image" src="https://github.com/user-attachments/assets/555e631e-9484-4767-988a-23281d4001f8" />








