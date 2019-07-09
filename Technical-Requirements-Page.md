## Creating and using an instance of AutoGrad.py

IMPORTANT: If this is your first time using AutoGrad, kindly make sure you have installed all module requirements from ```requirements.txt```

### Step 1: Create a new file and import AutoGrad class into it. 

Eg. In test.py

```from modules.AutoGrad import AutoGrad```

### Step 2: Create an instance of AutoGrad

```a = AutoGrad()```

### Step 3: Use load_names_from_csv() method to get all the names from the CSV

NOTE: The CSV for the class should be in ```assets/students-details```
Also load_names_from_csv() takes one argument which is the name of the file.

```
done = a.load_names_from_csv('SuaCode Africa 1')
if done:
    print("done")
```

Eg. ```load_names_from_csv('SuaCode Africa 1')``` will load from ```assets/students-details/SuaCode Africa 1.csv``` into the class and will be attached to a name-ID pairs dictionary on the class called **self.names_vs_ids.**

### Step 4:  Use the Sheets abstraction (YOYO - You're on your own)
```
from modules.Sheets import Sheets

sheets = Sheets()
```

Use Sheets.py and/or *gspread* to create a new Sheet with the names. 
Add columns to hold marks for assignments 1 through to 4 as well as first resubmissions.
