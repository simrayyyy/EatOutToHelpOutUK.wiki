# Welcome to the EatOutToHelpOutUK wiki!  (Version 1.3, 8 Aug 2020, 1631 GMT+1)

Government site updated the url link from "https://www.tax.service.gov.uk/eat-out-to-help-out/find-a-restaurant/results?postcode=l39+4qp" to "https://www.tax.service.gov.uk/eat-out-to-help-out/find-a-restaurant/results?lookup=l39+4qp", thus requiring a minor change in the code.

***
# Welcome to the EatOutToHelpOutUK wiki!  (Version 1.2, 5 Aug 2020, 0426 GMT+1)

### 1) Source of Data
The data we will use is retrieved from the UK government’s official website:
https://www.tax.service.gov.uk/eat-out-to-help-out/find-a-restaurant
The website allows users to input their postcode. It will return the list of restaurants
participating in the Eat Out to Help Out scheme within 5 miles of the specified postcode.
In this example, we will be using the postcode "L39 4QP" for demonstration purposes.
Results obtained shows 80 restaurants within 5 miles of L39 4QP.

### 2) Extracting data from the site to .csv format
Now, we will have to use the code from the code file "EatOutToHelpOut.py" located in the repo
and run it through a python platform to extract and parse the "Name" and "Address" of the
participating eateries into a .csv file. All you need to do is to run it and input your postcode.
Note: You will have to do a pip install of the modules (csv, requests, html) that are required if
you do not have them!

### 3) Creating a personal Google Map
* Go to Google Maps, select the "Menu" tab on the top left, select "Your places", go to the "MAPS" tab and select "CREATE MAP"
* Click on "Import", "Select a file from your device", find your .csv file and open it
* For "Choose columns to position your placemarks", select "Address" and click on "Continue"
* For "Choose a column to title your markers", select "Name" and click on "Finish".
Now it will show all the places that was listed on the website!

### 4) Troubleshooting problems
There were a few situations where I was helping my friend load the places near them
and there were some that were not loaded. This can be rectified manually and it is
usually around 0-3 incidences per 100 samples.
Unfortunately, we have not found a way to link these destinations with the actual Google
Maps business page. We will need to take a look at this and perhaps if someone in the
community knows how to solve this issue that would be great!

## For now, what we have is a code that can visualize the restaurants participating in the scheme!



***

# Welcome to the EatOutToHelpOutUK wiki! (Version 1.1, 5 Aug 2020)

This is to provide a step-by-step manual on how to use the code at the start to the final product of visualizing the results on Google Maps! I use Jupyter Notebook but any python processing platform will work.

### 1) Checking Data
The first thing you want to do is to check the information on the official government website (https://www.tax.service.gov.uk/eat-out-to-help-out/find-a-restaurant/?_ga=2.4603571.1850882643.1596374356-556899206.1586462775) by inputting your post code to look at the list of restaurants participating in this scheme. I will use the postcode "L39 4QP" for demonstration purposes in this example. Results obtained shows 80 restaurants within 5 miles of L39 4QP!

### 2) Saving information from that site to .txt format
Now, we will have to use the code from the code file "EatOutToHelpOut.py" located in the repo and run through a python platform to extract the "Name" and "Address" of the participating eateries into a .txt file. I usually find the file by just pressing my Windows key and search for the document "L394QP", moving it to somewhere accessible.

### 3) Converting .txt into .xlsx
Open a new Excel document, go to the "Open" tab, search for the .txt file and open it. A new small window "Text Import Wizard" will appear. You need to:

* Toggle "Delimited" and press "Next"
* Deselect "Tab", Toggle "Other" and in the empty box type \ and press "Next"
* Press "Finish"

What you will get now is 2 columns, the first column with the "Names" of restaurants and the second column with the "Address" of restaurants.

* Right click on the first row on the left and insert a new row at the top
* I will input the headers "Name" and "Address" respectively so that it is convenient for me to look at the data
* "File" > "Save As" > Select Excel Workbook (.xlsx) format and select "Save" Now you have neat classified information in an .xlsx format!

### 4) Creating a personal Google Map
* Go to Google Maps, select the "Menu" tab on the top left, select "Your places", go to the "MAPS" tab and select "CREATE MAP"
* Click on "Import", "Select a file from your device", find your .xlsx file and open it
* For "Choose columns to position your placemarks", select "Address" and click on "Continue"
* For "Choose a column to title your markers", select "Name" and click on "Finish". Now it will show all the places that was listed on the website!

### 5) Troubleshooting problems
There were a few situations where I was helping my friend load the places near them and there were some that were not loaded. This can be rectified manually and it is usually around 0-3 incidences per 100 samples.

Unfortunately, we have not found a way to link these destinations with the actual Google Maps business page. We will need to take a look at this and perhaps if someone in the community knows how to solve this issue that would be great!

## For now, what we have is a code that can visualise the restaurants participating in the scheme!