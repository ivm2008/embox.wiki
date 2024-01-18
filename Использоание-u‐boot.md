u-boot - легкий в использовании и настройки загрузчик. Нашел у себя плату Banana Pi P2 zero и воспользовался опытом [maisvendoo](https://habr.com/ru/users/maisvendoo/): [Запуск ОСРВ Embox на Banana Pi M1](https://habr.com/ru/articles/774178/). В итоге написал простенький скрипт для формирования SD-карточки под эту плату
```
#!/bin/bash
# разметка SD
echo '1. создание разделов'
(
 echo o;

 echo n;
 echo p;
 echo 1;
 echo 2048;
 echo +100M;
 echo;
 
 echo n;
 echo p;
 echo 2;
 echo;
 echo +8G;
 echo;
  
 echo w;
) | fdisk /dev/sdc

echo 'Ваша разметка диска'
fdisk -l /dev/sdc

echo '2. Очистка первого раздела'
dd if=/dev/zero of=/dev/sdc bs=1K count=1023 seek=1

echo '3. Копирование u-boot'
dd if=u-boot-sunxi-with-spl.bin of=/dev/sdc bs=1024 seek=8

echo '4.Форматирование дисков'
mkfs.vfat /dev/sdc1
mkfs.ext2 /dev/sdc2

echo '5. Установка embox'
mount /dev/sdc2 /mnt
mkdir /mnt/boot
mount /dev/sdc1 /mnt/boot

mkimage -C none -A arm -T script -d boot.cmd boot.scr

cp boot.scr /mnt/boot
cp ../embox/build/base/bin/embox.bin /mnt/boot
umount /mnt/boot
umount /mnt
```
Все отлично запускается! Bpi Р2 zero производительная плата и на не много чего можно попробовать из-под embox, но не хватает сетевого драйвера надо попробовать сделать доступ к mmc. В сети есть сетеые драйвера для H2/H3 и на хабре есть полезная для этого случая статья https://habr.com/ru/articles/681738/  

Следующий шаг - сделать аналогичную загрузку для rpi 2b. Тут ситуация выглядит немного по другому из-за особенности загрузки ОС в малинке

* stage 1: работает on-chip ROM, загрузка **stage2** в L2 cache
* stage 2: работает bootcode.bin. Разрешение SDRAM и загрузка **stage 3**
* stage 3: работает loader.bin. Загружается start.elf, переход к **stage 4**
* stage 4: start.elf грузит образ ОС из файла, указанного  строке kernel=<имя файла> config.txt:
>> kernel=<имя файла>

Дополнительно нужен файл fixup.dat (непонятно для чего, но пока его оставил). Все эти файлы можно получить из любой сборки линукс для rpi2b, я взял из сборки buildroot. В итоге на карточке создаем раздел fat16 (c флажками boot и lba), копируем туда файлы:

* bootcode.bin
* loader.bin
* start.elf
* fixup.dat
* config.txt

1. В config.txt добавляем строку **enable_uart=1** и **kernel=u-boot-nodtb.bin**. 
2. Собираем u-boot c rpi_2_defconfig и копируем на карточку файл u-boot-nodtb.bin.
3. Собираем embox и копируем на карточку embox.bin
4. Для автозагрузки embox создаем файл boot.cmd:

```
load mmc 0:1 0x8000 embox.bin
go 0x8000
```
выполняем команду
```
 mkimage -C none -A arm -T script -d boot.cmd boot.scr
```
копируем файл boot.scr на карточку. И, voilà, embox стартует... но пока не до конца :((





 