Формируем основные файлы MyBuild и Makefile в папке embox/third-party/lib/libiec61850. Тут более-менее все понятно если смотреть как выглядят эти файлы других библиотек. С Makefile немного сложнее:
1. У релиза библиотеки libiec61850 на github нет md5.. ну это не проблема - используем любой сайт, где онлайн считается md5 (например https://www.strerr.com/ru/md5_file.html )
2. Нет описания глобальных переменных, которые определяют компилятор, флажки компиляции и основные пути include. Поэтому пользуем $(info ... ) и смотрим что можно применить.  Сразу понятно, что надо использовать **EMBOX_GCC** всместо **CROSS_COMPILE** - тогда сразу находятся все include в embox и т.д. Аналогично с остальными:  **EMBOX_CFLAGS**,  **EMBOX_LDFLAGS**.
3. Правим основной Makefile библиотеки и строим makefile.patch - просто добавляем ветку   **ifeq($(TARGET), EMBOX)** и определяем значения внутренних переменных Makefile. Добавляем пути для поиска include в embox
```
LIB_INCLUDE_DIRS += $(SRC_DIR)/compat/posix/include
LIB_INCLUDE_DIRS += $(SRC_DIR)/compat/linux/include
LIB_INCLUDE_DIRS += $(SRC_DIR)/include
```
4. Запускаем сборку и строим patch файлов библиотеки в которых не те пути в #include, другое обозначение констант  или неопределенные вызовы функций (временно просто комментируем). Что не нашлось:
* функция **tcdrain** ( hal/serial/linux/serial_port_linux.c ) - функция ожидания конца передачи при записи в UART.
* константа **DT_DIR** ( hal/filesystem/linux/file_provider_linux.c ) - определяет что этот элемент файловой системы является директорией
* константы **SIOCGIFINDEX** и **SIOCGIFHWADDR** ( hal/ethernet/linux/ethernet_linux.c )  - используются в функция сокетов ethernet. Одну нашлась в интернете: **#define SIOCGIFINDEX _IOWR('i', 32, struct ifreq)**, только не уверен что правильная..
* функция **timegm** ( src/common/conversions.c ), пришлось все закомментировать, оставив только local time.
В итоге все собралось и запускается в qemu.

Для тестирования работы библиотеки создаем проект с приложением из примеров библиотеки. Для простоты выбрал server_example_basic_io.  По аналогии с другими проектами в embox/project создаем папки:
 
```
project/server61850
    cmds
        basic_io
    templates
       x86_qemu
       arm_qemu
```

в папку cmds/basic_io копируем файлы примера: server_example_basic_io.c, static_model.c и static_model.h и создаем файл MyBuild

```
package embox.project.server61850.cmd

@AutoCmd
@Cmd(name = "basic_io",
    help = "IEC61850 server basic i/o",
    man = '''
    AUTHOR
       Valery Iline ported to embox.
    ''')
@BuildDepends(third_party.lib.libiec61850)
@Build(stage=2)
module basic_io {
    source "server_example_basic_io.c"
    source "static_model.c"
   @NoRuntime depends third_party.lib.libiec61850
}
```


При сборке только одна ошибка: не определена функция **sinf()**. Вообще-то нужная функция. Похоже не полностью портированы библиотеки с математическими функциями?  Заменяем ее на константы и все собрается. qemu запускается и basic_io стартует..
