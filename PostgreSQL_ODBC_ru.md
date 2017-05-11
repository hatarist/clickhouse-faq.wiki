# PostgreSQL в качестве внешнего словаря по ODBC

На примере с Ubuntu. Устанавливаем unixODBC и ODBC-драйвер для PostgreSQL:

    sudo apt-get install -y unixodbc odbcinst odbc-postgresql

В `/etc/odbc.ini` (или `~/.odbc.ini`) пишем:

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
