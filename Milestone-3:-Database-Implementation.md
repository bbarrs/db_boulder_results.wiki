# Task 1: Database Creation
#### pre-import manipulation and transformation

removing diacritics
in last name, many accented characters that pose an issue do to encoding in excel and mySQL (??). we decided to clean our data by removing these accents.

first, we opened our .csv (we are using macs, so we opened our csv in Numbers). we then highlighted the column corresponding to "last name" with the accented characters with ctrl+shift+down:
<img width="151" alt="image" src="https://github.com/bbarrs/db_boulder_results/assets/64297233/397f22ad-ae98-4e60-b275-c03a2f45fda2">

copied this, and then pasted into 
https://codebeautify.org/remove-accents
click "remove accents", copy new text to clipboard, and then paste in csv in Numbers application (or corresponding Windows/Linux application).
<img width="703" alt="image" src="https://github.com/bbarrs/db_boulder_results/assets/64297233/98ab1bd5-8b27-40d9-a683-fd29fed793fb">
<img width="147" alt="image" src="https://github.com/bbarrs/db_boulder_results/assets/64297233/3b5d13b8-790f-470d-b270-7ec1506e70a2">
No accents!

DELETING "category" COLUMN:
click cell titled "category" -- at top of column, so doing ctrl+shift+down arrow highlights all cells beneath it in that column (and "category" cell)
delete
<img width="872" alt="image" src="https://github.com/bbarrs/db_boulder_results/assets/64297233/5dd9b5a1-91ca-40f8-b203-4c11a8def4f6">
to:
<img width="807" alt="image" src="https://github.com/bbarrs/db_boulder_results/assets/64297233/f26a4fd1-e657-40a1-a44c-61cac0fb1e7c">

PROPER CASING LAST NAME:
<img width="544" alt="image" src="https://github.com/bbarrs/db_boulder_results/assets/64297233/fbe78e29-1db3-4570-ab95-290eba807f52">
right click on last name column, and click "insert" -- this adds new column to left of "last name" column
In first cell in new column, write "LAST" as this will effectively be your new 


# Task 2: Data Importation

# Task 3: Execution of Example SQL Query