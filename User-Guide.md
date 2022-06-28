To install PassCollector, please visit the [download page](https://github.com/Ternary-Crew/PassCollector)
 and download the zip file. 

**Requirements:**
* Python 3.9 or Later.
* Python's pip installer

**Dependencies:**
* sqlite3
* hashlib
* tkinter
* functiontools
* trutle
* base64
* os
* cryptography
* customtkinter
* pillow

**Program Setup**
1. If Python 3.9 and/or pip installer haven't been downloaded, please install it.
2. Install each of the ten dependencies using pip. 
     > Example: `pip install sqlite3`
3. Download the PassCollector from the download page.
4. Open `PassCollector.py`

**How To Use PassCollector**

First, double click Passcollector.py
You'll need to create a master password.
![](https://github.com/Ternary-Crew/PassCollector/blob/main/Images/Homepage.PNG)

Once you created your master password, then you'll be able to enter the password vault.
![](https://github.com/Ternary-Crew/PassCollector/blob/main/Images/Vault.PNG)

After creating a master password, you'll have to login using the same password you created.
![](https://github.com/Ternary-Crew/PassCollector/blob/main/Images/Login.PNG)

**Security Notes**
1. Deleting `password_vault.db` will loose all the data within that vault. If deleted, users must re-create a new empty vault.
2. Inserting a total of 2 or more password would result preventing users from getting in despite inserting a correct password after 2 or more wrong password. If this happens then the users are forced to quit the application and open the program again.
