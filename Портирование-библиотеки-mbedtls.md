Портирование бибиотеки mbedtls сложностей не вызывает - несколько патчей и все, библиотека собирается. Другой вопрос - конфигурация библиотеки под конкретный проект. Нам необходимо добавить параметр, позволяющий с минимальными затратами собирать специальную версию mbedtls. В папке configs этой библиотеки (README.txt) предлагают два варианта управления конфигурацией:
1. заменить содержимое файла include/mbedtls/config.h 
2. указать путь к файлу конфигурации с помощью переменной CFLAGS:


`CFLAGS += "-I$PWD/configs -DMBEDTLS_CONFIG_FILE='<foo.h>'"`

Первый вариант проще. Достаточно в embox/third_party/lib/mbedtls добавить папку config, помеcтить туда конфигурационные файлы и передавать в mods.conf имя текущей конфигурации как имя файла. Любой разработчик сделает это без усилий, если в его проекте ему нужна особая конфигурация mbedtls. Итак:
1. В определение модуля mbedtls добавляем `option string tls_config="config"` , где config соответствует дефолтному файлу конфигурации mbedtls config.h
2. В Makefile библиотеки добавляем определение этой опции:

```
 define option_get_string
 $(shell echo OPTION_STRING_third_party__lib__mbedtls__$(1) | gcc -P -E -include $(SRCGEN_DIR)/include/config/third_party/lib/mbedtls.h -)
 endef
```

 
и под метку **$(BILD):** копирование файла конфиурации

```
$(BUILD) :
    
    cp config/$(call option_get_string,tls_config).h $(PKG_SOURCE_DIR)/include/mbedtls/config.h
    cd $(PKG_SOURCE_DIR) && ( \
    $(MAKE) MAKEFLAGS='$(EMBOX_IMPORTED_MAKEFLAGS)' lib; \
    )
    touch $@
```
 
Теперь достаточно в mods.conf добавить например `include third_party.lib.mbedtls(tls_config="iec61850")` и embox соберет mbedtls с опциями, указанными в файле config/iec61860.h (это файл параметров mbedtls для библиотеки libiec61850)

