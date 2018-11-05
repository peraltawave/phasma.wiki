## SQL Statements to create a test db to store coordinates
Sources:
>[stackOverflow](https://stackoverflow.com/questions/159255/what-is-the-ideal-data-type-to-use-when-storing-latitude-longitudes-in-a-mysql/25120203#25120203)
>Use DECIMAL(8,6) for latitude (90 to -90 degrees) and DECIMAL(9,6) for longitude (180 to -180 degrees). 6 decimal places is fine for most applications. Both should be "signed" to allow for negative values.

>[geoLocation HTML on peraltawave.com](https://www.peraltawave.com/geo/) >> make sure to allow location access

>[mySQL datatypes](https://dev.mysql.com/doc/refman/5.5/en/out-of-range-and-overflow.html) - landed on datatype `FLOAT' datatype after reading the stackOverflow article

>[Store coordinates in a string](https://stackoverflow.com/a/33941442) - Another perspective on storing coordinates in a string VARCHAR(35) - which rounds to seven decimal places. From source: you save resources on your server and you simply store the latitude and longitude together as a single string (VARCHAR), E.g.: "-0000.0000001,-0000.000000000000001" (35 length and if a number has more than 7 decimal digits then it gets rounded);



***

`DROP DATABASE IF EXISTS devCoordinates;`

`CREATE DATABASE devCoordinates;`

`USE devCoordinates;`

`CREATE TABLE devCoordinatesTable(`

  `record_id INT AUTO_INCREMENT NOT NULL,`

  `latitude FLOAT(10,6) NOT NULL,`

  `longitude FLOAT(10,6) NOT NULL,`

  `primary key(record_id)`

`);`

`SELECT * FROM devCoordinatesTable;`

`INSERT INTO devCoordinatesTable (latitude, longitude)`

`VALUES `

    `(32.25,-110.929614), -- red garter grill in tucson`

    `(32.33,-110.9330661); -- bayhorse tavern in tucson`