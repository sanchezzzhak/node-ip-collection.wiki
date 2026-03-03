* mysql - `varbinary(16)` + index
* pg    - `inet` + index
* Clickhouse - `IPv6` (support Ipv4 is ip format ::ffff:192.168.1.1) or FixedString(16)
* sqllite - `BLOB`

----

* PHP:
* insert data for php in mysql $ipBinary = inet_pton($ip);
* insert data for php in pg  $ipRaw = '1.1.1.1';
