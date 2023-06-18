When working with Firebase in our application, Cloud Functions provide a powerful way to automate certain actions based on events occurring within our database. They're especially helpful for creating, updating, and deleting data. This guide will provide you with a process to identify areas in our application where we can use Firebase triggers effectively. 

## Step 1: Understand the Scope of Our Application
Familiarize yourself with the application, its functionalities, and how it interacts with the Firebase database. Understanding the user flow and the points of interaction with the database will be key to identifying where to place Firebase triggers.

## Step 2: Map User Actions and Database Operations
List out all the user actions that lead to create, update, and delete operations in the database. Additionally, map out any automatic changes that happen in our database. 

## Step 3: Identify Operations Requiring Automation or Reaction
From the list made in Step 2, identify operations where you want some action to be automatically taken once the operation is successful. For instance, user registration (a create operation) might need an automated welcome email to be sent. 

## Step 4: Determine the Need for Data Validation and Transformation
Check if there are any operations where data validation or transformation is required before storing the data in the database. A Firebase trigger can perform these tasks before the data is stored. 

## Step 5: Spot Opportunities for Notifications
Identify operations that should result in a notification being sent to the user or to other parts of the application. For instance, when a database record is deleted, you might want to notify users who have that record in their user interface.

## Step 6: Review and Refine
After identifying the potential areas, review them to ensure the proposed triggers enhance the application's functionality or user experience. Avoid overusing triggers, as they can make debugging more complex and potentially increase your Firebase bill if not properly managed.

## Step 7: Document Identified Triggers
Once you've gone through all the steps and identified areas for triggers, make sure to document your findings. This will serve as a reference point when implementing the triggers and also provide a clear picture to the entire team on why and where triggers are being used.

Remember, triggers can be extremely helpful, but should be used judiciously. Each trigger adds to the complexity of the system and might have cost implications, so make sure every identified trigger provides sufficient value to the application.