# Объекты языка
В Getl поддерживается два объекта работы с Excel:
* excelConnection: соединение, которое указывает, где лежат файлы Excel
* excel: датасет, который читает данные из листа Excel

# Объявление Excel источника
Требуется в соединении задать путь хранения файлов Excel и в датасет описать параметры данных листа Excel и читаемых с него полей:
```groovy
// Регистрируем в репозитории соединение excel:con1
excelConnection('excel:con1', true) {
    // Путь хранения файлов (должна быть указанна переменная ОС EXCEL_PATH)
    path = '{EXCEL_PATH}/files'
}

// Регистрируем в репозитории датасет excel:data1
excel('excel:data1', true) {
    useConnection excelConnection('excel:con1')
    // Имя файла
    fileName = 'excel1.xlsx'
    // Имя листа
    listName = 'List1'
    // Первая строка заголовок
    header = true
    
    // Поля листа, перечисляются по порядку следования колонок листа
    field('field1') { type = stringFieldType; length = 50 }
    field('field2') { type = integerFieldType }
    field('field3') { type = dateFieldType }
    field('field4') { type = datetimeFieldType }
    field('field5') { type = numericFieldType; length = 12; precision = 2 }
}
```

# Чтение данных с Excel
При чтении записей можно задать лимит количества считанных записей:
```groovy
excel('excel:data1') {
    // Опции чтения
    readOpts { limit = 100 }
    // Обработать записи источника
    echRow { row ->
        println "field1: ${row.field1}, field1: ${row.field2}, field1: ${row.field3}, " +
                "field4: ${row.field4}, field5: ${row.field5}"
    }
    assert readRows <= 100
}
```

# Копирование записей в другой источник
Для копирования используется стандартный оператор etl.copyRows:
```groovy
// Создать буферную таблицу
embeddedTable('#buf', true) {
    tableName = 'excel_data'
    field = excel('excel:data1').field
    create()
}

// Выключить лимит
excel('excel:data1') {
    readOpts { limit = null }
}

// Копирование записей с Excel в буферную таблицу
etl.copyRows(excel('excel:data1'), embeddedTable('#buf'))

// Проверка количества записей
assert excel('excel:data1').readRows == embeddedTable('#buf').countRow() 
```
