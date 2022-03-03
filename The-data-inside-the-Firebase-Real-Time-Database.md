# The data inside the database
My website pulls five different types of data from the database, so this section of the explanation will be split into five subsections:

1. My CV.
2. The About Me string.
3. The Work Experience type.
4. The Project type.
5. The Contact Info type.

## My CV

There isn't much to say about this one, it is just a simple PDF uploaded to the firebase storage.

![image](https://user-images.githubusercontent.com/50583433/156662213-10e1c961-37d5-42f5-8af8-6083ccc989fd.png)

## The About Me string.

This is a string that contains the html code for the mat-card-content inside the **About Me** page.

The about_me string inside the database:

![image](https://user-images.githubusercontent.com/50583433/156663008-901ed39a-3954-4c92-b238-8b42dba2bde3.png)

## The Work Experience type.

Each of my previous work experience is stored inside the work_experience array. Each child inside the work_experience child has six properties:

1. description
2. employer
3. fromDate
4. untilDate
5. location
6. title

Each property is a simple string.

An example of a work_experience child inside the database:

![image](https://user-images.githubusercontent.com/50583433/156663580-b1d77786-7a12-4325-a9f9-0e85e17a0a66.png)

## The Project type.

The projects I've worked on in the past are stored inside the my_projects array. Each child inside the my_project array has six properties.

1. category
2. description
3. isFinished
4. languages
5. links
6. title

The category, description and title are string properties. The languages property is an array (or to be more accurate an "object" with integers as the key names),  and the links property is an object whose children obey the following rule: the key name is the name of the link and the key value is the link (for example, a links property inside a my_projects child will look like the following snippet)

![image](https://user-images.githubusercontent.com/50583433/156667166-e20543fc-e962-4977-91d2-9e4f1402a1ae.png)

An example of a my_projects child:

![image](https://user-images.githubusercontent.com/50583433/156665648-002135bd-ebe9-43ae-871a-ccfc49cb4e37.png)


## The Contact Info type

My contact info are also stored inside the database as a contact_info object with the following propertyies:

1. email
2. phoneNo
3. social

The email and phoneNo are string properties. The social is another array (same as languages array in the project type).

My contact info inside the database:

![image](https://user-images.githubusercontent.com/50583433/156667702-3280e812-414c-4ad6-a803-9ac2f829d932.png)
