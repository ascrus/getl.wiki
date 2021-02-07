# Объекты языка
В Getl поддерживается шесть типов объектов для работы с таблицами РСУБД:
* jdbcConnection: вендорные соединения на для работы с базой данных РСУБД
* table: вендорные датасеты для работы с таблицами БД
* view: датасеты для работы с представлениями БД
* query: датасеты для работы с SQL запросами
* embeddedConnection: соединение к встроенной в Getl БД
* embeddedTable: датасет для работы с таблицами встроенной в Getl БД

## Встроенная в Getl БД
Для хранения и обработки промежуточных данных можно использовать встроенную в Getl БД, реализованную на базе
H2 Database РСУБД. По умолчанию при старте приложения база доступна и располагается в памяти, работая в режиме inmemory.
Для описания датасетов таблиц встроенной БД не обязательно указывать соединение, по умолчанию будет использовано общее 
соединение Getl для работы с этой БД.  При необходимости можно зарегистрировать собственное соединение, задав для него 
хранение данных в файле БД по указанному пути.

## Соединения к РСУБД
Используйте для работы с РСУБД подходящее соединение по его названию:
* db2Connection, firebirdConnection, h2Connection, hiveConnection, impalaConnection, mssqlConnection, mysqlConnection, 
  netezzaConnection, netsuiteConnection, oracleConnection, postgresqlConnection, verticaConnection

## Датасеты таблиц РСУБД
Используйте для работы с таблицами РСУБД подходящий датасет по его названию:
* db2Table, firebirdTable, h2Table, hiveTable, impalaTable, mssqlTable, mysqlTable, netezzaTable, netsuiteTable, 
  oracleTable, postgresqlTable, verticaTable

# Объявление РСУБД источника
Требуется в соединении описать параметры подключения к серверу и в датасет описать параметры датасета:
```groovy
// Регистрируем в репозитории соединение mssql:con1 к БД MSSQL
mssqlConnection('mssql:con1', true) {
    connectHost = 'host1'
    connectDatabase = 'db1'
    login = 'user'
    password = 'password'
}

// Регистрируем таблицу mssql:table1 из БД MSSQL
mssqlTable('mssql:table1', true) {
    // Соединение к MSSQL
    useConnection mssqlConnection('mssql:con1')
    // Имя схемы таблицы в БД
    schemaName = 'schema1'
    // Имя таблицы в БД
    tableName = 'table1'

    // Поля датасета, при работе в Getl приводятся к нижнему регистру
    field('field1') { type = stringFieldType; length = 50; isNull = false }
    field('field2') { type = integerFieldType; isKey = true }
    field('field3') { type = dateFieldType; isNull = false }
    field('field4') { type = datetimeFieldType }
    field('field5') { type = numericFieldType; length = 12; precision = 2 }
}

// Регистрируем в репозитории соединение ora:con1 к БД Oracle
oracleConnection('ora:con1', true) {
    connectHost = 'host1'
    connectDatabase = 'db1'
    login = 'user'
    password = 'password'
}

// Регистрируем таблицу ora:table1 из БД Oracle
oracleTable('ora:table1', true) {
    // Соединение к Oracle
    useConnection oracleConnection('ora:con1')
    // Имя схемы таблицы в БД
    schemaName = 'schema1'
    // Имя таблицы в БД
    tableName = 'table1'
}

// Регистрируем в репозитории соединение ver:con1 к БД Vertica
verticaConnection('ver:con1', true) {
    connectHost = 'host1'
    connectDatabase = 'db1'
    login = 'user'
    password = 'password'
}

// Регистрируем таблицу ver:table1 из БД Vertica
verticaTable('ver:table1', true) {
    // Соединение к Vertica
    useConnection verticaConnection('ver:con1')
    // Имя схемы таблицы в БД
    schemaName = 'schema1'
    // Имя таблицы в БД
    tableName = 'table1'

    // Поля датасета, при работе в Getl приводятся к нижнему регистру
    field('field1') { type = stringFieldType; length = 50; isNull = false }
    field('field2') { type = integerFieldType; isKey = true }
    field('field3') { type = dateFieldType; isNull = false }
    field('field4') { type = datetimeFieldType }
    field('field5') { type = numericFieldType; length = 12; precision = 2 }
}

// Регистрируем представление mssql:view1 из БД MSSQL
view('mssql:view1') {
    // Соединение к MSSQL
    useConnection mssqlConnection('mssql:con1')
    // Имя схемы таблицы в БД
    schemaName = 'schema1'
    // Имя представления в БД
    tableName = 'view1'
}

// Регистрируем запрос ora:query1 к БД Oracle
query('ora:query1', true) {
    // Соединение к Oracle
    useConnection oracleConnection('ora:con1')
    
    // Текст запроса
    query = 'SELECT Count(DISTINCT field1) AS count_field1 FROM schema1.table1 WHERE field2 > {start}'
    
    // Параметры, используемые в запросе
    queryParams.start = 0
}
```

# Работа с объектами в БД
## Создание и удаление таблиц
За исключение источника NetSuite, все JDBC источники поддерживают создание и удаление таблиц в БД, в опциях создания и 
удаления таблиц можно задать дополнительные параметры, которые зависят от вендора источника:
```groovy
mssqlTable('mssql:table1') {
  // Опции создания таблицы
  createOpts {
    // Создать если не существует
    ifNotExists = true
    
    // Описание индекса для таблицы
    index('idx_table1_1') {
      // Обеспечить уникальность индекса
      unique = true
      // Поля в индексе
      columns = ['field1', 'field2']
      // Создать если не существует
      ifNotExists = true
    }
  }

  // Опции удаления таблицы
  dropOpts {
    // Удалять если существует
    ifExists = true
  }

  // Удалить таблицу
  drop()
  // Создать таблицу
  create()

  // Проверить, что таблица существует
  assert exists
}

verticaTable('ver:table1') {
  // Опции создания таблицы
  createOpts {
      // Задать ключ партиционирования таблицы
      partitionBy = 'Year(field3) * 100 + Month(field3)'
      // Задать сортировку супер проекции
      orderBy = ['field1', 'field2']
      // Задать сегментирование супер проекции
      segmentedBy = 'Hash(\'field1\') ALL NODES'
      // Создать если не существует
      ifNotExists = true
  }
  
  // Опции удаления таблицы
  dropOpts {
      // Удалять если существует
      ifExists = true
  }
  
  // Удалить таблицу
  drop()
  // Создать таблицу
  create()
  
  // Проверить, что таблица существует
  assert exists
}
```

## Получение списка полей
Для существующих таблиц, представлений или при описании SQL запросов не требуется описывать их поля, список полей
будет автоматически получен при первом обращении к ним. При необходимости можно явно перечитать список полей у таблицы БД:
```groovy
oracleTable('ora:table1') {
  // Получить список полей таблицы из БД
  retrieveFields()
}

view('mssql:view1') {
  // Получить список полей представления из БД
  retrieveFields()
}
```
Если для таблицы или представления будет указан явный набор полей, то при работе с таким датасетом он будет использоваться
при чтении и записи данных. При этом поля источника, которые не были указаны в списке полей будут игнорироваться при работе
с источником. В случае записи в источник может возникнуть ошибка, если у него есть NOT NULL поля, которые не были заданы
для датасета и не имеют DEFAULT значений.

## Удаление записей в таблицах БД
Для удаление записей в таблицах БД по условиям и полной очистка таблицы используйте методы deleteRows и truncate:
```groovy
mssqlTable('mssql:table1') {
  // Удалить записи по заданному условию
  deleteRows 'field2 < 1'
  
  // Очистить полностью таблицу
  truncate()
}
```

## Выполнение запросов к таблицам БД
Для получения количества записей таблицы или представления используйте метод countRow:
```groovy
assert view('mssql:view1').countRow('field1 IS NOT NULL') > 0
```

Для выполнения запроса над таблицей или представлением используйте метод select, в SQL запросе которого вместо явного 
имени таблицы можно использовать макропеременную {table}:
```groovy
verticaTable('ver:table1') {
  // Получить список уникальных field1
  def listField1 = select('SELECT DISTINCT field1 FROM {table} ORDER BY 1')
  println '*** Field1 list:'
  listField1.each { row ->
    println row.field1
  }
}
```

# Чтение данных с датасета из БД
При чтении записей можно задать лимит количества считанных записей и какое количество записей следует пропустить:
```groovy
view('mssql:view1') {
    // Опции чтения
    readOpts {
      // Считывать не более 100 записей
      limit = 100
      // Начинать считывание, пропустив 200 записей
      offs = 200 
      // Сортировка при чтении
      order = ['field1', 'field2']
    }
    // Обработать записи источника
    echRow { row ->
        println "field1: ${row.field1}, field1: ${row.field2}, field1: ${row.field3}, " +
                "field4: ${row.field4}, field5: ${row.field5}"
    }
    assert readRows <= 100
}
```
В случае указания лимита и смещения не забывайте задавать явную сортировку для чтения датасета, иначе результат будет
недостоверным.

Для таблиц БД при чтении записей можно задать условия фильтрации и сортировки и установить дополнительные опции от вендора:
```groovy
verticaTable('ver:table1') {
    // Опции чтения
    readOpts { 
      // Фильтрация по заданному условию
      where = 'field2 > {start}'
      // Параметры для формирования запроса к таблице
      queryParams.start = 0
      // Сортировка по заданным полям
      order = ['field1', 'field2']
      
      // Профилировать выполнение запроса с именем profile1 в таблицу профилирования Vertica
      label = 'profile1'
      
      // Вернуть 25% сэмплированных данных от общего набора
      tablesample = 25
    }
    // Обработать записи источника
    echRow { row ->
        println "field1: ${row.field1}, field1: ${row.field2}, field1: ${row.field3}, " +
                "field4: ${row.field4}, field5: ${row.field5}"
    }
}
```

# Запись данных в таблицу БД
Запись в датасеты JDBC производится с помощью подготовленных пакетных операторов. Для оптимизации скорости записи можно 
изменить размер пакета записей, который уходит на сервер в опциях записи датасета:
```groovy
oracleTable('ora:table1') {
  // Опции записи в таблицу
  writeOpts {
    // Посылать на сервер пакеты по 100 записей (по умолчанию 500)
    batchSize = 100
  }
}

// Запись в таблицу Oracle
rowsTo(oracleTable('ora:table1')) {
  // Код записи в источник
  writeRow { adder ->
    adder field1: 'a', field2: 1, field3: new Date(), field4: new Date(), field5: 123.45
    adder field1: 'b', field2: 2, field3: new Date(), field4: new Date(), field5: 234.56
  }
}
```

# Копирование записей в другой источник
Для копирования используйте стандартный оператор etl.copyRows:
```groovy
// Копирование записей из таблицы Oracle в таблицу Vertica
etl.copyRows(oracleTable('ora:table1'), verticaTable('ver:table1'))

// Проверка количества записей
assert oracleTable('ora:table1').readRows == verticaTable('ver:table1').countRow() 
```

# Пакетная загрузка CSV файлов в таблицу
Для РСУБД H2, Impala, Hive и Vertica поддерживается пакетная загрузка CSV файлов:
```groovy
// Зарегистрировать временный CSV файл на основе структуры таблицы Vertica  
csvTempWithDataset('csv:forbulk', verticaTable('ver:table1'))

// Выгрузить в файл записи из Oracle таблицы
etl.copyRows(oracleTable('ora:table1'), csvTemp('csv:forbulk'))

// Работа с таблицей Vertica
verticaTable('ver:table1') {
  // Загрузить указанный файл в таблицу Vertica
  bulkLoadCsv(csvTemp('csv:forbulk')) {
    // При обнаружении ошибок записывать в указанный файл, путь для которого указан в переменной ОС WORK_PATH
    exceptionPath = '{WORK_PATH}/vertica.bulkload.err'
    // При обнаружении некорректных значений полей записей записывать их в указанный файл, 
    // путь для которого указан в переменной ОС WORK_PATH
    rejectedPath = '{WORK_PATH}/vertica.bulkload.err'

    // Удалять файлы после успешной загрузки
    removeFile = true
  }
}
```

Если требуется загрузить множество файлов по маске, используйте пакетный режим загрузки по маске:
```groovy
// Включить разделение файлов при записи по 100 мб
csvTemp('csv:forbulk') {
  // Имя файла
  fileName = 'data'
  // Расширение файла
  extension = 'csv'
  // Опции записи
  writeOpts {
    // Разбивать по 100 мб при записи
    splitSize = 100 * 1024 * 1024
  }
}

// Выгрузить в файлы записи из Oracle таблицы
etl.copyRows(oracleTable('ora:table1'), csvTemp('csv:forbulk'))

// Работа с таблицей Vertica
verticaTable('ver:table1') {
  // Загрузить указанный файл в таблицу Vertica
  bulkLoadCsv(csvTemp('csv:forbulk')) {
    // Задать простую маску имени загружаемых файлов
    files = 'data.*.csv'
    // Или задать список имен загружаемых файлов
    files = ['data.0001.csv', 'data.0002.csv', 'data.0003.csv']
    // Или задать сложную маску имени загружаемых файлов
    files = filePath {
      // Маска поиска
      mask = 'data.{num}.csv'
      // Определить переменные маски
      variable('num') { type = integerFieldType; length = 4 }
    }

    // Загружать все найденные файлы группой в одном операторе загрузки в таблицу (работает только для Vertica таблиц)
    // В обратном случае каждый файл будет загружаться отдельной командой загрузки в таблицу
    loadAsPackage = true
    
    // При обнаружении ошибок записывать в указанный файл, путь для которого указан в переменной ОС WORK_PATH
    exceptionPath = '{WORK_PATH}/vertica.bulkload.err'
    // При обнаружении некорректных значений полей записей записывать их в указанный файл, 
    // путь для которого указан в переменной ОС WORK_PATH
    rejectedPath = '{WORK_PATH}/vertica.bulkload.err'

    // Удалять файлы после успешной загрузки
    removeFile = true
  }
}
```

В команде copyRows так же поддерживается опция перезагрузки данных из источника в приемник с помощью промежуточного 
временного CSV файла:
```groovy
// Выгрузить в файлы записи из Oracle таблицы в таблицу Impala
etl.copyRows(oracleTable('ora:table1'), impalaTable('imp:table1')) {
  // Выгрузить данные из источника в временный CSV файл и загрузить его в приемник пакетной загрузкой
  bulkLoad = true
  // При выгрузке формировать упакованный в GZ CSV файл
  bulkAsGZIP = true
}
```

# Управление транзакциями соединений БД
Если не задается явное управление транзакциями, каждая операция Getl стартует в неявной транзакции, которая фиксируется
при успешном завершении работы и откатывается при возникновении ошибок. Используйте явные операторы управления транзакциями,
если это требуется в рамках логики работы с источником РСУБД:
```groovy
verticaConnection('ver:con1') {
  // Выполнить код внутри единой транзакции
  transaction {
    verticaTable('ver:table1').deleteRows()
    etl.copyRows(mssqlTable('mssql:table1'), verticaTable('ver:table1'))
  }
  
  // Явно стартануть транзакцию
  startTrans()
  try {
    // Выполнить команды в транзакции
    executeCommand 'DELETE FROM schema1.table1'
    etl.copyRows(oracleTable('ora:table1'), verticaTable('ver:table1'))
  }
  catch (Exception e) {
    rollbackTran()
    throw e
  }
  commitTran()
}
```
