# Copy contents of .csv-file containing information about inflections/conjugations

You have composed an impressive amount of information about conjugations/inflections in a .csv-file, and now you want to use it in Gakusei. But how, you ask? Read on and you will find out!

## Basic information

Gakuseis database has support for grammar texts which contain information and names of inflections/conjugations. The table has the following columns:

- **id:** Unique id
- **book:** In what book can this info be found
- **course:** In what course is it taught
- **type:** ???
- **jp_short:** Short name in japansese
- **se_short:** Short name in swedish
- **related:** Related entries
- **sample:** Sample sentences
- **se_long:** Longer explanation in swedish
- **inflection_method:** What inflection method this row correlates to

Inflection methods refers to methods found in [this library](https://github.com/psandboge/japanese-grammar-utils/blob/master/src/main/java/se/sandboge/japanese/conjugation/Verb.java). All these columns (except for id) are nullable and can be left blank. However, make sure the rows in your file match up to these in the table, as your data will be jumbled otherwise. If your .csv-file matches this format, the act of copying will be a lot less painful.

## Copying to database

- Get the file where it needs to be
  - If you running your database in a docker container, will need to get your file onto it somehow. One solution is to use `docker cp ./your/file.csv <containerName>:/new/location/file.csv`.
  - If you need to move it to a remote server, `scp ./your/file <username@remote.example>:/new/location/file.csv` 
- Then get into your container: `docker exec -it <containerName> bash`. Alternatively, `ssh` to your server.
- Start the terminal for postgres: `psql -U <user>`
- Lastly, use `\copy` to copy the contents of your file into your table: `\copy contentschema.grammar_texts FROM '/new/location/file.csv' WITH (FORMAT csv, DELIMITER '|', HEADER);` This assumes that all information is present in the file. If, for example, the **inflection_method** row is missing, you have to specify what rows to fill in the table, like this: `\copy contentschema.grammar_texts(id, book, course, type, jp_short, se_short, related, sample, se_long) FROM '/new/location/file.csv' WITH (FORMAT csv, DELIMITER '|', HEADER);`. For more information, see the [official documentation](https://www.postgresql.org/docs/current/static/sql-copy.html). To avoid such a long command, empty rows can can be used as those rows would be empty anyway.