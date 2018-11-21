# Nespravne nastavene kodovanie v databaze
Ak vam to pada pri ukladani dat do databazy na niecom takom:

```
Incorrect string value: '\xF0\x90\x8D\x83\xF0\x90...' for column 'email' at row 1 ... SQLException
```
Tak je problem s kodovanim v databaze, a ziadne nastavenia jdbc nepomozu.
Bolo to tak dane pri vytvoreni vasej loaklnej testdb

```
SHOW VARIABLES WHERE Variable_name LIKE 'character\_set\_%' OR Variable_name LIKE 'collation%';
```
vam zobrazi nastavene kodovanie

sleduj character_set_database, malo by byt utf8mb4 (mozno aj utf8)

ak nie je, nastavis to: (testdb je to co je za adresou v jdbc v persistence subore.

```
ALTER DATABASE testdb CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci;
```

a restartuj databazu

mozes si aj zobrazit info z konkretnej tabulky

```
SHOW FULL COLUMNS FROM users;
```