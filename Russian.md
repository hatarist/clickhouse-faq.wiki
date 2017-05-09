## FAQ по ClickHouse (на русском)

## Содержание
 - [Где можно посмотреть изменения в новых версиях?](https://github.com/hatarist/clickhouse-faq/wiki/Russian#%D0%93%D0%B4%D0%B5-%D0%BC%D0%BE%D0%B6%D0%BD%D0%BE-%D0%BF%D0%BE%D1%81%D0%BC%D0%BE%D1%82%D1%80%D0%B5%D1%82%D1%8C-%D0%B8%D0%B7%D0%BC%D0%B5%D0%BD%D0%B5%D0%BD%D0%B8%D1%8F-%D0%B2-%D0%BD%D0%BE%D0%B2%D1%8B%D1%85-%D0%B2%D0%B5%D1%80%D1%81%D0%B8%D1%8F%D1%85)
 - [Как открыть доступ к серверу по сети?](https://github.com/hatarist/clickhouse-faq/wiki/Russian#%D0%9A%D0%B0%D0%BA-%D0%BE%D1%82%D0%BA%D1%80%D1%8B%D1%82%D1%8C-%D0%B4%D0%BE%D1%81%D1%82%D1%83%D0%BF-%D0%BA-%D1%81%D0%B5%D1%80%D0%B2%D0%B5%D1%80%D1%83-%D0%BF%D0%BE-%D1%81%D0%B5%D1%82%D0%B8)
 - [Есть DateTime, нету Date. Можно ее автоматически заполнять при вставке?](https://github.com/hatarist/clickhouse-faq/wiki/Russian#%D0%A3-%D0%BD%D0%B0%D1%81-%D0%B2-%D1%82%D0%B0%D0%B1%D0%BB%D0%B8%D1%86%D0%B5-%D0%B5%D1%81%D1%82%D1%8C-%D1%81%D1%82%D0%BE%D0%BB%D0%B1%D0%B5%D1%86-timestamp-datetime-%D0%94%D0%BB%D1%8F-%D0%B4%D0%B2%D0%B8%D0%B6%D0%BA%D0%B0-mergetree-%D0%BD%D1%83%D0%B6%D0%B5%D0%BD-%D1%81%D1%82%D0%BE%D0%BB%D0%B1%D0%B5%D1%86-%D1%81-date-%D0%9A%D0%B0%D0%BA-%D0%B7%D0%B0%D0%BF%D0%BE%D0%BB%D0%BD%D0%B8%D1%82%D1%8C-%D1%81%D1%82%D0%BE%D0%BB%D0%B1%D0%B5%D1%86-%D1%81-%D0%B4%D0%B0%D1%82%D0%BE%D0%B9-%D0%BD%D0%B0%D0%B8%D0%BC%D0%B5%D0%BD%D1%8C%D1%88%D0%B8%D0%BC%D0%B8-%D1%83%D1%81%D0%B8%D0%BB%D0%B8%D1%8F%D0%BC%D0%B8)
 - [PostgreSQL и ODBC](https://github.com/hatarist/clickhouse-faq/wiki/Russian#%D0%9A%D0%B0%D0%BA-%D0%BF%D0%BE%D0%B4%D0%BA%D0%BB%D1%8E%D1%87%D0%B8%D1%82%D1%8C-postgresql-%D0%B2-%D0%BA%D0%B0%D1%87%D0%B5%D1%81%D1%82%D0%B2%D0%B5-%D0%B2%D0%BD%D0%B5%D1%88%D0%BD%D0%B5%D0%B3%D0%BE-%D1%81%D0%BB%D0%BE%D0%B2%D0%B0%D1%80%D1%8F-%D0%BF%D0%BE-odbc)
 - [Ссылки на сторонние библиотеки/клиенты](https://github.com/hatarist/clickhouse-faq/wiki/Russian#%D0%9A%D0%B0%D0%BA%D0%B8%D0%B5-%D0%B5%D1%81%D1%82%D1%8C-%D0%B1%D0%B8%D0%B1%D0%BB%D0%B8%D0%BE%D1%82%D0%B5%D0%BA%D0%B8%D0%BA%D0%BB%D0%B8%D0%B5%D0%BD%D1%82%D1%8B-%D0%B4%D0%BB%D1%8F-%D1%80%D0%B0%D0%B7%D0%BD%D1%8B%D1%85-%D1%8F%D0%B7%D1%8B%D0%BA%D0%BE%D0%B2-%D0%BF%D1%80%D0%BE%D0%B3%D1%80%D0%B0%D0%BC%D0%BC%D0%B8%D1%80%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D1%8F)

### Где можно посмотреть изменения в новых версиях?

В чейнджлоге: [CHANGELOG.md](https://github.com/yandex/ClickHouse/blob/master/CHANGELOG.md).

---

### Как открыть доступ к серверу по сети?

Добавить/изменить в `clickhouse-server/config.xml` тег `<listen_host>`, например:

    <listen_host>10.55.33.77</listen_host>

Можно раскомментировать имеющуюся там запись с `::`, в таком случае ClickHouse будет доступен по всем IP-адресам сервера.

    <!-- <listen_host>::</listen_host> -->

---

### У нас в таблице есть столбец timestamp (DateTime). Для движка MergeTree нужен столбец с Date. Как заполнить столбец с датой наименьшими усилиями?

Можно создать столбец `date Date DEFAULT toDate(timestamp)`, а при INSERT'е данных в таблицу не указывать его во входящих данных:

    :) INSERT INTO table (timestamp, s1, s2, x, y) VALUES ('2017-03-23 13:37:00', 'hello', 'world', 123, 456);

В итоге в добавленной строке появится значение, исполненное выражением, указанным нами в DEFAULT:

    :) SELECT * FROM table;

    ┌───────date─┬───────────timestamp─┬─s1────┬─s2────┬───x─┬───y─┐
    │ 2017-03-23 │ 2017-03-23 13:37:00 │ hello │ world │ 123 │ 456 │
    └────────────┴─────────────────────┴───────┴───────┴─────┴─────┘

---

### Как подключить PostgreSQL в качестве внешнего словаря по ODBC?

На примере с Ubuntu. Устанавливаем unixODBC и ODBC-драйвер для PostgreSQL:

    sudo apt-get install -y unixodbc odbcinst odbc-postgresql

В `/etc/odbc.ini` (`~/.odbc.ini`) пишем:

    [DEFAULT]
    Driver = myconnection

    [myconnection]
    Description         = PostgreSQL connection to my_db
    Driver              = PostgreSQL Unicode
    Database            = my_db
    Servername          = 127.0.0.1
    UserName            = username
    Password            = password
    Port                = 5432
    Protocol            = 9.3
    ReadOnly            = No
    RowVersioning       = No
    ShowSystemTables    = No
    ConnSettings        =

В XML-конфиге словаря ClickHouse:

    <dictionary>
        <name>table_name</name>
        <source>
            <odbc>
                <!-- в connection_string можно указывать следующие параметры: -->
                <!-- DSN=myconnection;UID=username;PWD=password;HOST=127.0.0.1;PORT=5432;DATABASE=my_db -->
                <connection_string>DSN=myconnection</connection_string> <!-- может потребоваться `UID=username;PWD=password;` -->

                <!-- <db>my_db</db> -->
                <table>postgresql_table</table>
                <!-- <where></where> -->
            </odbc>
        </source>
        <lifetime>
            <min>300</min>
            <max>360</max>
        </lifetime>
        <layout>
            <hashed/>
        </layout>
        <structure>
            <id>
                <name>id</name>
            </id>
            <attribute>
                <name>some_column</name>
                <type>UInt64</type>
                <null_value>0</null_value>
            </attribute>
            <!-- и так далее -->
        </structure>
    </dictionary>

Может понадобиться в `odbc.ini` указать полный путь до библиотеки с драйвером:

    DRIVER=/usr/local/lib/psqlodbcw.so

---

### Какие есть библиотеки/клиенты для разных языков программирования?

##### C++

 - [artpaul/clickhouse-cpp](https://github.com/artpaul/clickhouse-cpp)

##### C#

 - [killwort/ClickHouse-Net](https://github.com/killwort/ClickHouse-Net)

##### Golang

 - [roistat/go-clickhouse](https://github.com/roistat/go-clickhouse) - использует HTTP-протокол
 - [kshvakov/clickhouse](https://github.com/kshvakov/clickhouse) - использует нативный протокол (по порту 9000)

##### PHP

 - [smi2/tabix.ui](https://github.com/smi2/tabix.ui) - веб-интерфейс с возможностью визуализации данных (ранее [smi2/clickhouse-frontend](https://github.com/smi2/clickhouse-frontend))
 - [smi2/phpClickHouse](https://github.com/smi2/phpClickHouse)
 - [smi2/phpMigrationsClickhouse](https://github.com/smi2/phpMigrationsClickhouse) - инструмент для миграций

##### Python

 - [Infinidat/infi.clickhouse_orm](https://github.com/Infinidat/infi.clickhouse_orm) - ORM
 - [hatarist/clickhouse-cli](https://github.com/hatarist/clickhouse-cli) - CLI-клиент
 - [cloudflare/sqlalchemy-clickhouse](https://github.com/cloudflare/sqlalchemy-clickhouse) - драйвер для SQLAlchemy
 - [xzkostyan/clickhouse-sqlalchemy](https://github.com/xzkostyan/clickhouse-sqlalchemy) - еще драйвер для SQLAlchemy


### А репозитории?

- [CentOS](https://github.com/redsoftbiz/clickhouse-rpm/)
- [Mac OS X](https://github.com/hatarist/homebrew-clickhouse/)