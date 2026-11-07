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


**Add below OS groups**

##Root
groupadd -g 54327 asmdba

groupadd -g 54328 asmoper

groupadd -g 54329 asmadmin

<img width="583" height="125" alt="Screenshot 2026-10-29 140537" src="https://github.com/user-attachments/assets/71d301fd-83c1-4f93-972d-63db6a89ce44" />



<img width="652" height="102" alt="image" src="https://github.com/user-attachments/assets/ab6ee2b9-94ed-4f6e-9d16-e1a08d8b1e6a" />

**Addasmdba as secondary group to Oracle user**

usermod -a -G asmdba oracle

Create Grid User

useradd -u 54331 -g oinstall -G dba,asmdba,asmoper,asmadmin,racdba grid

**Change the password for Oracle and Grid user**


<img width="928" height="268" alt="Screenshot 2026-10-29 140907" src="https://github.com/user-attachments/assets/cb76e075-8373-444d-bbb6-fc4b70a1811c" />


 **Change passwd oracle**


** Change passwd grid**

<img width="928" height="268" alt="Screenshot 2026-10-29 140907" src="https://github.com/user-attachments/assets/c6bdf0bf-77c4-4e6b-8866-be1431c2d9c7" />


**Create the Directories for Oracle Database installation**

mkdir -p /u01/app/oracle

mkdir -p /u01/app/oracle/product/19.0.0/dbhome_1

chwon -R oracle:oinstall /u01

<img width="671" height="107" alt="Screenshot 2026-10-29 141344" src="https://github.com/user-attachments/assets/bc3db56b-ded6-48c1-8bdd-ca1b0700c30b" />


**Create the Directories for Oracle Grid installation**

mkdir –p  /u01/app/grid

mkdir –p  /u01/app/grid/product/19.0.0/grid_home

chown -R grid:oinstall  /u01/app/grid

chmod-R 775 /u01

 **Configure Oracle ASM**

oracleasm configure -i

<img width="692" height="272" alt="Screenshot 2026-10-29 142408" src="https://github.com/user-attachments/assets/b91acb49-02ac-4723-ae3d-587cf14341f0" />

**init 0**

**Newly added disk**


<img width="1080" height="805" alt="Screenshot 2026-10-29 143157" src="https://github.com/user-attachments/assets/dba0dc07-37e6-43c4-85ca-9ccb87f4354d" />
<img width="1075" height="612" alt="Screenshot 2026-10-29 143559" src="https://github.com/user-attachments/assets/46ab654b-c7e6-4ee8-a8ad-97d6c1db277b" />

**Create separate ASM Disk for each partition**

fdisk -l

fdisks -l /dev/sdb

oracleasm createdisk DATA /dev/sdb1


oracleasm createdisk FRA/dev/sdb2









<img width="1075" height="612" alt="image" src="https://github.com/user-attachments/assets/f6b890c6-1188-460c-8f66-402637215167" />


# From Root

**df -h**

<img width="630" height="335" alt="Screenshot 2026-10-29 145256" src="https://github.com/user-attachments/assets/7f5b8f48-7c4d-4012-a5a9-b70c31e87c53" />


**Unzip 19c grid software under grid home **

_cd $ORACLE_HOME_

unzip linuxx64_12201_grid_home.zip -d /u01/app/grid/product/19.0.0/grid_home




<img width="1146" height="790" alt="image" src="https://github.com/user-attachments/assets/cb677c5e-3d84-4e52-8069-736150c1fbda" />


**Again unzip oracle software under oracle home**

<img width="682" height="470" alt="image" src="https://github.com/user-attachments/assets/a8bc0b76-8379-4714-809b-ce32dc1fc355" />


# go to cd $grid_home then run ./gridsetup.sh


<img width="705" height="467" alt="Screenshot 2026-10-29 151609" src="https://github.com/user-attachments/assets/4c123b76-e05c-4e1a-85e9-bea2708f11c9" />

<img width="807" height="607" alt="Screenshot 2026-10-29 152100" src="https://github.com/user-attachments/assets/ac2fafce-7018-4a8b-9943-52cf93439e7d" />

<img width="803" height="603" alt="Screenshot 2026-10-29 152843" src="https://github.com/user-attachments/assets/501ac1b9-2ca7-4fce-b4c3-5db181eede80" />

## run this script in root

<img width="706" height="212" alt="Screenshot 2026-10-29 153453" src="https://github.com/user-attachments/assets/975dbcc8-a6ae-442e-be3a-77da03961a39" />

**select another disk FRA**

<img width="975" height="557" alt="Screenshot 2026-10-30 102208" src="https://github.com/user-attachments/assets/e3352d41-e5bb-4786-9c36-6b002ee72d48" />

****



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


**login oracle user then **

go to cd $oracle_home/bin

**create database**

then run
./dbca

<img width="585" height="252" alt="Screenshot 2026-10-30 102604" src="https://github.com/user-attachments/assets/cc003605-69b0-4e2b-a173-33b110ebce69" />







