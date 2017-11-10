## How to manually add your user to a course in the database.

#### Step 1:
Find your "_id" in **users**. Go to **courses** and add your "_id" in the list of "students" to a course of your choice. Save and go to _Step 2_.

#### Step 2:
Go to **features** and create a new feature with your user "_id", (click "New document"):
```json
{
    "user": "your user id",
    "badges": [],
    "progress": [],
    "__v": 0
}
```
save, copy the generated feature "_id" and continue to _Step 3_.

#### Step 3:
With the new feature "_id" go back to **courses** and now add the feature "_id" in the "features" list in the course you added you user "_id" before. Copy the "_id" for the course you want to add you to, save and continue to _Step 4_.

#### Step 4:
Go to **users**, find your user and add the course "_id" to the "courses" list. Save and you are done!
