Sav2Cart -- утилита командной строки для преобразования исполнимого .SAV-файла в формат картриджа УКНЦ.

Картридж для УКНЦ имеет размер 24 Кб = 24576 байт. Это "естественное" ограничение на размер файла, который можно преобразовать в формат картриджа.

Если .SAV-файл оказывается слишком большой для картриджа, то утилита пытается сжать этот файл с помощью алгоритма RLE.

(Добавлено 2018-11-10) Если не удаётся достаточно сжать файл с помощью RLE, то утилиты пытается сжать файл с помощью алгоритма LZSS.
(Добавлено 2019-10-15) Если после сжатия LZSS тоже не влезает, то применяется сжатие LZ4.

Формат командной строки (под Windows опции начинаются со знака '/', под Linux/MacOS со знака '-'):
```
Sav2Cart [options] <inputfile.SAV> <outputfile.BIN>
Options:
    /none - try to fit non-compressed
    /rle  - try RLE compression
    /lzss - try LZSS compression
    /lz4  - try LZ4 compression
    /lzsa1 - try LZSA1 compression                                                                                                                                                                          
    /lzsa2 - try LZSA2 compression    
    (no compression options) - try all on-by-one until fit
```

Пример использования:
```
> Sav2Cart.exe HWYENC.SAV HWYENC.BIN
Input file: HWYENC.SAV
Input file size 47616. bytes
SAV Start       001000  0200    512
SAV Stack       134674  b9bc  47548
SAV Top         134672  b9ba  47546
SAV image size  133674  b7bc  47036
Input file is too big for cartridge: 47616. bytes, max 24576. bytes
RLE input size 47036. bytes
RLE output size 33070. bytes (70.31 %)
RLE encoded size too big: 33070. bytes, max 24064. bytes
LZSS input size 47036. bytes
LZSS output size 23507. bytes (49.98 %)
LZSS decode check done, decoded size 47036. bytes
Output file: HWYENC.BIN
Done.
```
