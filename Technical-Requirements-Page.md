## Creating and using an instance of AutoGrad.py for SHEETS issue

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


***

## Working with the modules individually.

You can test/work with the individual modules separately during development.

For eg. in Issue #75 on returning a grade, we can test using ```classroom/modules/Teacher.py```

### Step 1: Create an instance of Teacher.py 

Let's say test.py is in the root dir.
```
from classroom.modules.Teacher import Teacher

a = Teacher() # Create and connect to Google
api = a.get_instance() # Get instance so you can do the raw Google API calls

# make raw API calls. eg ..
results = api.courses().list(pageSize=10).execute()
print(results)

```

### Step 2:  Returning results

Return a new grade for this person's results using these details and the [Google Classroom API](https://developers.google.com/classroom)

```
submissionId Cg4I6s_I5ocBEMKM-8yJAQ
userId 100502606489466634143
courseId 36325932193
```