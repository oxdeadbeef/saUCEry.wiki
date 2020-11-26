# Accessing Flash Drive X from linux
The Flash Drive X partition is just a LUKS parition

## What is LUKS?

**Linux Unified Key Setup**

LUKS is the standard for Linux hard disk encryption. By providing a standard on-disk-format, it does not only facilitate compatibility among distributions, but also provides secure management of multiple user passwords. In contrast to existing solution, LUKS stores all setup necessary setup information in the partition header, enabling the user to transport or migrate his data seamlessly.

## Requirements
You need access to a Linux machine. It does not matter which. 

You only need `cryptsetup`

### Ubuntu/Debian packages

`sudo apt install -y cryptsetup`

### Redhat/CentOS
`sudo yum install -y cryptsetup`

## Mounting
Lookup the UUID of the ALU on which the machine you created the Flash Drive X on.

E.g. 8800AABBCCDD1A2B  _(It is a UPPER case string that is 16 characters in length and follows base 16 (hex))_

### Find the device to mount
run

```
$ lsblk -flp -o NAME,FSTYPE
NAME              FSTYPE
/dev/sda
/dev/sda1         ext4
/dev/sda2         vfat
/dev/sdc
/dev/sdc1         crypto_LUKS
```

/dev/sdc1 is of type `crypto_LUKS`. That is the encrypted partition

### Decrypting the partition
Using `crypsetup` do the following
`echo -e "UUID\n" | sudo cryptsetup luksOpen /dev/sdc1 usbluks

_NOTE: replace <UUID> with the 16 character UUID of the machine that created the partition. In this case `8800AABBCCDD1A2B`_

If it succeeds just check command status `echo $?`  (0 means success)

If you look now at 
```
$ lsblk -fp
NAME                FSTYPE LABEL UUID                                 MOUNTPOINT
/dev/sda
|-/dev/sda1         ext4   AtomicPi
|                                e61ce767-b948-4de8-b305-00bce950372e /
`-/dev/sda2         vfat         4B43-BF2D
/dev/sdc
`-/dev/sdc1         crypto       bb037fc3-5a5b-4f46-86fd-1a01d02341b3
  `-/dev/mapper/usbluks
                    ext4   usbluks
                                 d0a77441-e01c-4205-a53b-582e06dac2f4
```

You will now see that there is a `/dev/mapper/usbluks` in the list. This is the unencrypted partition.

You can now mount this partition

```
$ sudo mount /dev/mapper/usbluks /mnt
$ df /mnt
Filesystem          1K-blocks    Used Available Use% Mounted on
/dev/mapper/usbluks  14956424 8240800   5936156  59% /mnt
```

```
$ cd /mnt
$ tree 
app_store/
|-- Pixelcade
|   |-- 50-pixelcade.rules
|   |-- __MACOSX
|   |   |-- alu
|   |   |   `-- decoded
|   |   |-- animations
|   |   |   `-- gifsource
|   |   |       `-- decoded
|   |   |-- arcadenet
|   |   |-- console
|   |   |-- cox
|   |   |-- fonts
|   |   |-- images
|   |   |   `-- decoded
|   |   |-- jre11
|   |   |   |-- bin
|   |   |   |-- conf
[ Stuff removed ]
|-- CoinOpsX
```

## Adding another key
LUKS filesystems support multiple keys. There are 8 Slots available.

To see what key definitions are there. 
```
$ sudo cryptsetup luksDump /dev/sdc1
LUKS header information for /dev/sdc1

Version:        1
Cipher name:    aes
Cipher mode:    xts-plain64
Hash spec:      sha256
Payload offset: 4096
MK bits:        256
MK digest:      d1 a0 29 e6 44 fe 73 e2 30 f0 5a 1c 95 74 c0 d0 e7 68 85 03
MK salt:        76 aa 6d e7 1b f6 dc 3b 55 25 55 3c 31 7e 29 9a
                7c fa 28 94 f1 ea 8f c1 27 b9 49 98 80 68 a3 cd
MK iterations:  58724
UUID:           bb037fc3-5a5b-4f46-86fd-1a01d02341b3

Key Slot 0: ENABLED
        Iterations:             939584
        Salt:                   5d d8 bd 20 04 bb 61 f9 a0 64 2d 6d 92 13 e7 b6
                                76 8c 98 a7 9c 15 b4 c2 b3 fe 85 b4 2b 33 ac de
        Key material offset:    8
        AF stripes:             4000
Key Slot 1: DISABLED
Key Slot 2: DISABLED
Key Slot 3: DISABLED
Key Slot 4: DISABLED
Key Slot 5: DISABLED
Key Slot 6: DISABLED
Key Slot 7: DISABLED
```
There are 7 addition key slots. To add another for another ALU. Get its UUID

```
$ sudo cryptsetup luksAddKey /dev/sdc1
Enter any existing passphrase: <ORIGINAL UUID>
Enter new passphrase for key slot: <NEW UUID>
Verify passphrase: <NEW UUID>
```

```
$ sudo cryptsetup luksDump /dev/sdc1
LUKS header information for /dev/sdc1

Version:        1
Cipher name:    aes
Cipher mode:    xts-plain64
Hash spec:      sha256
Payload offset: 4096
MK bits:        256
MK digest:      d1 a0 29 e6 44 fe 73 e2 30 f0 5a 1c 95 74 c0 d0 e7 68 85 03
MK salt:        76 aa 6d e7 1b f6 dc 3b 55 25 55 3c 31 7e 29 9a
                7c fa 28 94 f1 ea 8f c1 27 b9 49 98 80 68 a3 cd
MK iterations:  58724
UUID:           bb037fc3-5a5b-4f46-86fd-1a01d02341b3

Key Slot 0: ENABLED
        Iterations:             939584
        Salt:                   5d d8 bd 20 04 bb 61 f9 a0 64 2d 6d 92 13 e7 b6
                                76 8c 98 a7 9c 15 b4 c2 b3 fe 85 b4 2b 33 ac de
        Key material offset:    8
        AF stripes:             4000
Key Slot 1: ENABLED
        Iterations:             687140
        Salt:                   f9 0e 3b c3 83 e1 4f 76 e9 96 22 07 d7 49 be fc
                                23 fa 3f f0 89 d4 ef 96 a7 89 07 e6 85 ac 3b d9
        Key material offset:    264
        AF stripes:             4000
Key Slot 2: DISABLED
Key Slot 3: DISABLED
Key Slot 4: DISABLED
Key Slot 5: DISABLED
Key Slot 6: DISABLED
Key Slot 7: DISABLED
```
Now I have 2 ALUs assigned to the same parition. 

I usually then add in a third key. Which can be whatever as a *simple* key thats easy to remember.. like `atgames` or `admin`. Just for ease of use and not having to keep track of the UUIDs
 
## Unmounting the partition

```
$ sudo umount /mnt
$ sudo cryptsetup luksClose usbluks
```