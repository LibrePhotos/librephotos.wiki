Currently, the md5 hash of photo is used as a primary key. We want to move to ULID (https://github.com/ulid/spec) 
We have to migrate the old database schema to the new one:

E.g. write a class (extending Operation)  that:
* Adds the new hash_content column
* iterates through all the images in the DB, 
* creates a hash from the image contents¹ (without metadata, imo also won’t work here likely)
* add the hash to the hash_content  field
* save, next image

After that, create a another class that extends Operation which:
* Creates a new ULID field in the front (if supported by DB)
* Ideally create it with the date of the picture if supported by the python impl
  * We should just use the upload date for the ULID.
  * Google will use the upload date for sorting photos which do not have exif dates

After that, create a another class that extends Operation which:
* Set the primary key to the new syntetic ULID field
* Removes the FK references from child tables (using SQL)
* Removes the primary key from the photo table (using SQL)


After that, create a another class that extends Operation which:
* Recreates the foreign key constraints by pointing to the ULID of the photo²

¹) See Open Discussion Hashing
²)  For this I would like to take a look at the table first. There are multiple possible options on how to proceed.
e.g. each face could be in a mapping table: ULID of photo, posx, posy, ULID of person. No hash needed.
If the photo CONTENTS changed (i.e. not metadata), it would create a new photo with a new ULID => problem solved.

Reference: 
https://docs.djangoproject.com/en/3.1/ref/migration-operations/