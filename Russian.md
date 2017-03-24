## FAQ по ClickHouse (на русском)

**Q: Где можно узнать вкратце про изменения в новых версиях?**  
**A:** В чейнджлоге: [CHANGELOG.md](https://github.com/yandex/ClickHouse/blob/master/CHANGELOG.md).

---

**Q: Как открыть доступ к серверу по сети?**  
**A:** Добавить/изменить в `clickhouse-server/config.xml` тег `<listen_host>`, например:

    <listen_host>10.55.33.77</listen_host>

Можно раскомментировать имеющуюся там запись с `::`, в таком случае ClickHouse будет доступен по всем IP-адресам сервера.

    <!-- <listen_host>::</listen_host> -->

---

**Q: У нас в таблице есть столбец timestamp (DateTime). Для движка MergeTree нужен столбец с Date. Как заполнить столбец с датой наименьшими усилиями?**  
**A:** Можно создать столбец `date Date DEFAULT toDate(timestamp)`, а при INSERT'е данных в таблицу не указывать его во входящих данных:

    :) INSERT INTO table (timestamp, s1, s2, x, y) VALUES ('2017-03-23 13:37:00', 'hello', 'world', 123, 456);

В итоге в добавленной строке появится значение, исполненное выражением, указанным нами в DEFAULT:

    :) SELECT * FROM table;

    ┌───────date─┬───────────timestamp─┬─s1────┬─s2────┬───x─┬───y─┐
    │ 2017-03-23 │ 2017-03-23 13:37:00 │ hello │ world │ 123 │ 456 │
    └────────────┴─────────────────────┴───────┴───────┴─────┴─────┘

---

**Q: Как подключить PostgreSQL в качестве внешнего словаря по ODBC?**  
**A:** На примере с Ubuntu:

Устанавливаем unixODBC и ODBC-драйвер для PostgreSQL:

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

