So you accidentally deleted something, and need it back. Follow the steps below to restore from a snapshot, export missing data and restore it to the production instance. 

### Step 1 
Find the latest snapshot

![Screenshot from 2023-10-11 17-55-51](https://github.com/restarone/violet_rails/assets/35935196/b534f93a-fed6-4685-8f39-b59f3109eb21)

### Step 2 
Select the snapshot and click on "restore snapshot"
![Screenshot from 2023-10-11 17-55-58](https://github.com/restarone/violet_rails/assets/35935196/dd3992ad-3ef2-4c1d-ba93-0965dfc612c7)


### Step 3
Now you have a DB instance that has the latest snapshot (that hopefully contains the data you are missing)
![Screenshot from 2023-10-11 17-56-19](https://github.com/restarone/violet_rails/assets/35935196/c9ced4da-2ad9-4343-87c2-2aea53be1a11)

### Step 4
Connect to it with PG admin and navigate to the database, schema and table you need. Select backup. Make sure to save the backup in a place you can find
![Screenshot from 2023-10-11 17-56-32](https://github.com/restarone/violet_rails/assets/35935196/a57b15d3-fb3b-4942-bca8-0b9b536540c3)

### Step 5
Connect to the production database, select the schema and table you need, select restore
![Screenshot from 2023-10-11 17-56-46](https://github.com/restarone/violet_rails/assets/35935196/470ab331-050d-483c-9c6a-59057f18d96f)
