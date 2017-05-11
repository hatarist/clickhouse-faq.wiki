## FAQ по ClickHouse (на русском)

## Содержание
 - [Где можно посмотреть список изменений в новых версиях?](https://github.com/hatarist/clickhouse-faq/wiki/Russian#%D0%93%D0%B4%D0%B5-%D0%BC%D0%BE%D0%B6%D0%BD%D0%BE-%D0%BF%D0%BE%D1%81%D0%BC%D0%BE%D1%82%D1%80%D0%B5%D1%82%D1%8C-%D0%B8%D0%B7%D0%BC%D0%B5%D0%BD%D0%B5%D0%BD%D0%B8%D1%8F-%D0%B2-%D0%BD%D0%BE%D0%B2%D1%8B%D1%85-%D0%B2%D0%B5%D1%80%D1%81%D0%B8%D1%8F%D1%85)
 - [Как открыть доступ к серверу по сети?](https://github.com/hatarist/clickhouse-faq/wiki/Russian#%D0%9A%D0%B0%D0%BA-%D0%BE%D1%82%D0%BA%D1%80%D1%8B%D1%82%D1%8C-%D0%B4%D0%BE%D1%81%D1%82%D1%83%D0%BF-%D0%BA-%D1%81%D0%B5%D1%80%D0%B2%D0%B5%D1%80%D1%83-%D0%BF%D0%BE-%D1%81%D0%B5%D1%82%D0%B8)
 - [Есть DateTime, нету Date. Можно ее автоматически заполнять при вставке?](https://github.com/hatarist/clickhouse-faq/wiki/Russian#%D0%A3-%D0%BD%D0%B0%D1%81-%D0%B2-%D1%82%D0%B0%D0%B1%D0%BB%D0%B8%D1%86%D0%B5-%D0%B5%D1%81%D1%82%D1%8C-%D1%81%D1%82%D0%BE%D0%BB%D0%B1%D0%B5%D1%86-timestamp-datetime-%D0%94%D0%BB%D1%8F-%D0%B4%D0%B2%D0%B8%D0%B6%D0%BA%D0%B0-mergetree-%D0%BD%D1%83%D0%B6%D0%B5%D0%BD-%D1%81%D1%82%D0%BE%D0%BB%D0%B1%D0%B5%D1%86-%D1%81-date-%D0%9A%D0%B0%D0%BA-%D0%B7%D0%B0%D0%BF%D0%BE%D0%BB%D0%BD%D0%B8%D1%82%D1%8C-%D1%81%D1%82%D0%BE%D0%BB%D0%B1%D0%B5%D1%86-%D1%81-%D0%B4%D0%B0%D1%82%D0%BE%D0%B9-%D0%BD%D0%B0%D0%B8%D0%BC%D0%B5%D0%BD%D1%8C%D1%88%D0%B8%D0%BC%D0%B8-%D1%83%D1%81%D0%B8%D0%BB%D0%B8%D1%8F%D0%BC%D0%B8)
 - [PostgreSQL и ODBC](https://github.com/hatarist/clickhouse-faq/wiki/PostgreSQL_ODBC_ru)
 - [Сторонние библиотеки/клиенты/инструменты](https://github.com/hatarist/clickhouse-faq/wiki/ThirdParty_ru)

### Где можно посмотреть список изменений в новых версиях?

В чейнджлоге: [CHANGELOG.md](https://github.com/yandex/ClickHouse/blob/master/CHANGELOG.md).
Он может не обновляться/быть неполным. Самый лучший способ - читать описания коммитов :)

---

### Как открыть доступ к серверу по сети?

Добавить/изменить в `clickhouse-server/config.xml` тег `<listen_host>`, например:

    <listen_host>10.55.33.77</listen_host>

Можно раскомментировать имеющуюся там запись с `::`, в таком случае ClickHouse будет доступен по всем IPv4/IPv6-адресам сервера:

    <listen_host>::</listen_host>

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
