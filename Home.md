ls = list

ls -l = long list

echo = can be used to create a file

nano = can be used to create a file

clear = clears the terminal

pwd = shows you your current directory

cd = directory change ex: cd Documents

lsblk -f = show's the type of file system is used

![image](https://user-images.githubusercontent.com/122931092/224179053-bd6c4e78-af9a-41f3-978a-d82ff0a4368c.png)

cat = shows what is in a file

![image](https://user-images.githubusercontent.com/122931092/224178806-b9948685-eb20-4ca9-b75e-fae23370b9db.png)


![image](https://user-images.githubusercontent.com/122931092/224177752-9898a309-17aa-4c7f-9c4b-d7a5206a449e.png)

r=read w=write x=execute d=file type

In Lenox U stands for the owner

Absolute Directory change- ex: /home/user1/Documents/dir1

cd .. = brings you back one step in your current working directory

sudo su makes you a root admin

su class brings you back 

cd exc/whatever directory = allows you to get all the way back to a directory that is back in the directory tree

who = shows who is the current user

nano shellScript.sh = creates a script that runs multiple commands at once

![image](https://user-images.githubusercontent.com/122931092/224183012-99794731-09ae-433c-b141-cc81514cafd0.png)

![image](https://user-images.githubusercontent.com/122931092/224183550-e6aabb3b-becf-4161-a5c5-ea849ede7391.png)

This command turned the shellScript into a usable file

![image](https://user-images.githubusercontent.com/122931092/224183877-1307fde2-20fa-4ece-894d-988d2af54e0d.png)

This shows how to run the file

---------------------------------------------------------------------------------------------------------------------------------------------------------

Disk partitioning is for organizing files or to run different operating systems

MBR Partitioning Schemes- DOS is the same scheme, it was the first partitioning scheme. Limitations: 1. can only support 4 primary partitions 2. It only supports a partition size up to 2TB.

GPT Partitioning scheme- Can support up to 128 primary partitions.

commands in windows:

diskpart

list disk

select disk #

list partition

In Linux letters represent the disks and numbers represent the partitions = sda, sdb, sdc are disks, sda1 sda2 are partitions - any number can be given to a partition

Commands in Linux:

lsblk shows all the disks

![image](https://user-images.githubusercontent.com/122931092/226475624-9191c211-9971-4e0e-a9fa-e9b456e1ada4.png)
this image shows another command to see the disks and how to get access to use the command

![image](https://user-images.githubusercontent.com/122931092/226475766-8d467b4d-ece9-4fbc-911d-60ba53c5b41a.png)
this is what it shows

IDE disks look like this: /dev/hdx x can be any letter

![image](https://user-images.githubusercontent.com/122931092/226477669-ee37a7ed-aeb5-4351-8e0a-9329867533de.png)

the commands that pop up after doing this allows you to create a partition

![image](https://user-images.githubusercontent.com/122931092/226478313-a88f95ec-c76a-4305-9bf4-134626c5b04d.png)

![image](https://user-images.githubusercontent.com/122931092/226490170-8b592237-f7ad-45c7-98b2-a04e586f4150.png)

mkdir mntPnt1- creates the directory

sudo mount /dev/sdb1

![image](https://user-images.githubusercontent.com/122931092/227371898-f784c898-b9ba-4b71-be41-e31dbc371cd1.png)
this is what those commands do

![image](https://user-images.githubusercontent.com/122931092/227372130-cbe833ab-7a92-4c7a-a0fc-d177b25432a4.png)
The bottom command changes the owner of the mount

![image](https://user-images.githubusercontent.com/122931092/227372365-aa427328-4212-4908-94d1-c2b68763623d.png)
this brings you to the mount directory and creates a text file in that directory

![image](https://user-images.githubusercontent.com/122931092/227372963-a0d248ad-c4cf-4d6a-8318-579d19192cb8.png)
this shows how to unmount, you cannot be in the directory when trying to unmount

noatime- do not update the access time

![image](https://user-images.githubusercontent.com/122931092/227373598-5f3aca22-1486-454f-b9cf-f312b29b1c43.png)
remounts the partition as read only

 if- input file

of- output file

![image](https://user-images.githubusercontent.com/122931092/227374274-d27f23dd-6f78-4856-bc52-ace94d685773.png)
the command for creating a dd image

sudo sha1sum /dev/sdb1 is to show the SHA1 hash of your input image

sha1sum image1.dd shows the SHA1 has of your output image

md5sum image1.dd shows the MD5 hash

![image](https://user-images.githubusercontent.com/122931092/227375990-8ecfaba6-5403-4e77-a724-4d4b17bbb44b.png)
This command gets rid of bad sectors in an image

![image](https://user-images.githubusercontent.com/122931092/227377186-b0e13f5e-3d96-48f4-88ef-15488da02c21.png)
this command makes your image a synced image, which means that bad sectors are filled with place holders

![image](https://user-images.githubusercontent.com/122931092/227377585-39ea3c87-42cf-4754-8eb9-3602c137f0af.png)
any number can be placed as the copying number, this is changing the block size

---------------------------------------------------------------------------------------------------------------------------------------------------------

The file system is used as a map to show you where the files are stored in the disk.

Once a partition is mounted, it is called  a volume.

dd for disk wiping - sudo dd if=/dev/zero of=/dev/sdb1 conv=noerror,sync bs=1M

chown- change owner

![image](https://user-images.githubusercontent.com/122931092/228078966-5c46fa9c-715c-4fc8-8f60-dc76ea608ad0.png)
In this image it shows me mounting the disk, and changing the owner of the disk to me


![image](https://user-images.githubusercontent.com/122931092/228081828-b47b32e0-72ca-479f-a8e9-7402865a075f.png)
this is where I copied a partition from one disk into another disks mount

---------------------------------------------------------------------------------------------------------------------------------------------------------

Imaging- sudo dd if=/dev/sdb of=image.dd

restoring- sudo dd if=imag.dd of=/dev/sdd

clone- sudo dd if=/dev/sdb of=/dev/sdc

nc -l 'server #'

nc -l 'ip address' 'server #'

To connect to a server you need to get the ip address, ip -br a is the command to get the ip address

![image](https://user-images.githubusercontent.com/122931092/229638897-808ca93c-355a-4d59-9542-d12a1bd279da.png)
![image](https://user-images.githubusercontent.com/122931092/229638927-37e38aee-4b17-4df5-9edd-99b575bd04df.png)

echo "words" > for120.txt

nc -l 12345 < for120.txt

This is typed in windows- nc.exe ip of the other machine port # > for120.txt

Then type dir to see the file

Bind shell- 
![image](https://user-images.githubusercontent.com/122931092/230503453-08cf8aac-5805-486c-a27d-aef9146c032e.png)

Reverse shell- rm -f /tmp/fifo; mkfifo /tmp/fifo;

---------------------------------------------------------------------------------------------------------------------------------------------------------

![image](https://user-images.githubusercontent.com/122931092/231891492-1bcb02d0-2ada-4246-8564-e79ff147dd1a.png)

These tools all you to read the media in an E01 file

![image](https://user-images.githubusercontent.com/122931092/231892246-4b14b925-a285-49e1-ad87-26ae61234a62.png)

This command shows the hashes stored in the E01 image

![image](https://user-images.githubusercontent.com/122931092/231892403-401fdbfa-ae67-4102-a7a3-60a92b3b91f6.png)

this command shows all of the data in the E01 image

![image](https://user-images.githubusercontent.com/122931092/231894079-49cfd173-e5b7-43c2-bc2c-0aa6c1669185.png)

this creates an E01 image in Linux, it will ask for a case number and a description which you can fill with whatever. It will ask for a media type, click enter for the default. Then you have to click if its physical or logical, type logical. Then it will ask what format you want, for the class click enter because the default is encase6. For compression method click enter. For compression level click enter. For start to acquire at offset, click enter. For the # of bytes to acquire click enter. For evidence segment file size in bytes click enter. Keep clicking enter for the rest. 

![image](https://user-images.githubusercontent.com/122931092/231895633-1d445ff3-bf6f-404b-8dda-21750c584647.png)

This mounts the E01 image to a directory

sudo fdisk -l dir1/ewf1 shows you the content of the disk, the directory and image may be different

![image](https://user-images.githubusercontent.com/122931092/231897704-0dc66c22-62b6-410f-9503-114c7e10d693.png)

you dont have to use offset if you have a logical image

 the partition starts at sector 128. since each sector is 512 bytes, then we can determine the starting byte as 128*512. this is the math to figure out the offset.

ewfverify -d SHA1

---------------------------------------------------------------------------------------------------------------------------------------------------------
![image](https://github.com/AriannaB1/DFNotes/assets/122931092/2ff3d67e-77d5-41dd-90f0-5ee8569441b7)
How to see domain accounts and local accounts

![image](https://github.com/AriannaB1/DFNotes/assets/122931092/8dcb3ece-3308-40ed-9a9a-68aaa9b4a380)

How to see the attributes of a folder or file

![image](https://github.com/AriannaB1/DFNotes/assets/122931092/2ecf7463-981f-47be-ad18-5f88baff1380)

How to use different commands for attrib

![image](https://github.com/AriannaB1/DFNotes/assets/122931092/7e244d11-979a-4d79-8579-85deae170942)

this is how to use robocopy to copy files to a directory

![image](https://github.com/AriannaB1/DFNotes/assets/122931092/12d1cc96-3f2b-4e84-bbaa-8a9c80fdce9a)

this allows us to see files and folders that may be hidden even with the hidden files box checked
