## rt11dsk
Command-line utility used to work with UKNC floppy/IDE disk images.

Disk image commands:
 * `rt11dsk l <ImageFile>` -- list image contents
 * `rt11dsk e <ImageFile> <FileName>` -- extract file
 * `rt11dsk a <ImageFile> <FileName>` -- add file

Hard disk image commands:
 * `rt11dsk hl <HddImage>` -- list HDD image partitions
 * `rt11dsk hx <HddImage> <Partn> <FileName>` -- extract partition to file
 * `rt11dsk hu <HddImage> <Partn> <FileName>` -- update partition from the file

Parameters:
 * `<ImageFile>` is UKNC disk image in .dsk or .rtd format
 * `<HddImage>` is UKNC hard disk image file name
 * `<Partn>` is hard disk image partition number, 0..23
 * `<FileName>` is a file name to read from or save to
