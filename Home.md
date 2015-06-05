# mysql_etl.py
We were attempting to export tables out of mysql to Hive and ran into an issue where this particular table had LONGBLOB column type which Sqoop did not care for :). So this is what we did:
1.Create a new TEXT column
2. Convert contents of LONGBLOB column into text (utf8), save in new column
3. Delete old column.


