# MSDX

## What is it?

It is an SD-card based floppy disk replacement for MSX computers.

## What does it do?

It adds the ability to mount standard .DSK images and access them as if they were a physical floppy drive.

## How does it do that?

With a couple of simple commands available from BASIC and DOS you can list the files present on the SD card and make a suitable .DSK image available as the MSX-DOS drive A:.

At machine power-up or RESET a simple menu is presented briefly allowing you, dear user, to choose whether to:

* Boot the default disk image
  * Press the B key
* Drop into DiskBASIC
  * Press the D key
* Boot the last mounted disk image
  * Press nothing

DiskBASIC has 2 new CALL commands. They are available on function keys, and appear with shift-F4 and shift-F5.

Shift-F4 gives a partial command: `_mount("`. Complete the command with the name of the disk image you wish to mount. For example: `_mount("chuckie")`. The '.DSK' extension may be specified but it is assumed if missing.

Shift-F5 gives the command `_cat`, which performs a directory listing of the files and folders on the SD card. The name cat was chosen to:

* distinguish the command from DIR
* match my other devices :D

## What sort of SD card works?

Any, I think. Happy to be proved wrong.

## What do I need on my SD card?

You need some .DSK images, and optionally any MSX .COM programs you wish to run. In order to remember what image is currently mounted, a file 'drive-a.txt' is stored in a folder named 'MSDX'. The text file simply contains the name of the last image mounted. The prototype code sometimes fails to create this file if it's not already present. It's a known bug and can be worked around by creating the directory and text file manually.

I have prepared a simple disk image for starters, and I use this as my DEFAULT.DSK. This image boots into MSX-DOS. It contains:

* MOUNT.COM
* _.COM
* DEFAULT.DSK

MOUNT.COM performs the same function as the BASIC extension.

_ executes the COM file passed as a parameter directly from the SD card. This is to somewhat mirror the '_' convention adopted by DiskBASIC as a short cut for CALL. For DOS however, a space is required between the low dash and the command. So, for example, to execute CAT.COM from the SD card you would type:

`A> _ CAT`

Ultimately the COMMAND.COM shell would be patched to allow executing COM files directly from SD card.

Example content for an SD card is available [HERE](https://github.com/charlierobson/sdx-vitamins/blob/master/msdx-sdcard.zip). Click the 'view raw' or 'download' links.


