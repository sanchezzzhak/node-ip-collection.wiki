* mysql - `varbinary(16)` + index (for ipv4+ipv6)
* pg    - `inet` + index (for ipv4+ipv6)
* Clickhouse - `IPv6` (support Ipv4 is ip format ::ffff:192.168.1.1) or FixedString(16)
* sqllite - `BLOB` (for ipv4+ipv6)

----

* PHP:
* insert data for php in mysql $ipBinary = inet_pton($ip);
* insert data for php in pg  $ipRaw = '1.1.1.1';
