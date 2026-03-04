**UkncArcMan** — это разархиватор для различных форматов архиваторов, использовавшихся на УКНЦ.

На текущий момент поддерживает форматы: LZS/LZA и FCU.
Определяет формат по началу файла.

Команды:
- `l` — листинг архива
- `t` — проверка целостности архива
- `x` — разархивация всего в текущую папку.

Командная строка: `UkncArcMan <команда> <путь к файлу архива>`

Пример: `UkncArcMan l FCUSRC.FCU`
```
UkncArcMan
Command: l
Input file: FCUSRC.FCU
File size: 33792 bytes
Detected format: FCU
  Offset     Name        Date       Original    Compressed
00000000  COMPIL.COM  18-Sep-1994    1 blocks     66 bytes
00000050  FCUD  .MAC  28-Nov-1994   20 blocks   3776 bytes
00000f1e  SELF  .MAC  15-Aug-1994   22 blocks   4160 bytes
00001f6c  FCU   .MAC  23-Dec-1994   28 blocks   5408 bytes
0000349a  FCUMNG.MAC  23-Dec-1994   45 blocks   7948 bytes
000053b4  FCUE  .MAC  09-Jan-1995   20 blocks   3708 bytes
0000623e  FCU   .SAV  09-Jan-1995   25 blocks   8606 bytes
  7 files, 161 blocks.
```

Исходники утилиты: [nzeemin/ukncbtl-utils/tree/master/UkncArcMan](https://github.com/nzeemin/ukncbtl-utils/tree/master/UkncArcMan)