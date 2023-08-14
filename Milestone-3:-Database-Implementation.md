# Task 1: Database Creation
#### pre-import manipulation and transformation

removing diacritics
in first and last name, many accented characters that pose an issue do to encoding in excel and mySQL (??). we decided to clean our data by removing these accents.

first, we opened our .csv (we are using macs, so we opened our csv in Numbers). we then highlighted the column corresponding to "last name" with the accented characters with ctrl+shift+down:
<img width="151" alt="image" src="https://github.com/bbarrs/db_boulder_results/assets/64297233/397f22ad-ae98-4e60-b275-c03a2f45fda2">

copied this, and then pasted into 
https://codebeautify.org/remove-accents
click "remove accents", copy new text to clipboard, and then paste in csv in Numbers application (or corresponding Windows/Linux application).
<img width="703" alt="image" src="https://github.com/bbarrs/db_boulder_results/assets/64297233/98ab1bd5-8b27-40d9-a683-fd29fed793fb">
<img width="147" alt="image" src="https://github.com/bbarrs/db_boulder_results/assets/64297233/3b5d13b8-790f-470d-b270-7ec1506e70a2">
No accents!

The exact same process applies to "first name" column.
save your changes.

DELETING "category" COLUMN:

now, open excel.
click cell titled "category" -- at top of column, so doing ctrl+shift+down arrow highlights all cells beneath it in that column (and "category" cell)
delete
<img width="69" alt="image" src="https://github.com/bbarrs/db_boulder_results/assets/64297233/f726af03-bce7-4841-8eb2-59a218f64a23">
<img width="198" alt="image" src="https://github.com/bbarrs/db_boulder_results/assets/64297233/0d7bc790-0c81-4e18-afda-52078428d038">

PROPER CASING FIRST AND LAST NAME:
<img width="544" alt="image" src="https://github.com/bbarrs/db_boulder_results/assets/64297233/fbe78e29-1db3-4570-ab95-290eba807f52">
right click on last name column, and click "insert" -- this adds new column to left of "last name" column
In first cell in new column, write "LAST" as this will effectively be your new 


# Task 2: Data Importation

# Task 3: Execution of Example SQL Query