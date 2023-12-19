When importing data into Lite, the file is stored in a temporary location on the server so it can be read into R. 

## Import data from file

1. File gets uploaded to the server and stored as a temporary file
2. File gets read into R
3. After import success, temporary file is deleted

## Import data from URL

1. URL gets downloaded as a temporary file
2. File gets read into R
3. Once the session ends, the temporary file will be deleted 

**NOTE**: this behavior will be updated to delete the file after import

## Import data via GET parameters (e.g., `?url=https://someplace.com/myfile.csv`)

1. URL gets downloaded as a temporary file
2. File gets read into R
3. After import, temporary file is deleted