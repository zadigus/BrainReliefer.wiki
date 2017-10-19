# Definitions
1. An item is either an intrant or an action.
# Requirements
1. The user can 

    1.1 Add an item

    1.2 Remove an item

    1.3 Update an item's priority

2. Item edition is not allowed; in order to modify an item, the user needs to delete it and create a new item with the desired data. 
3. Before pushing data to the server, the application pulls it from the server. After pulling the data from the server, there can't be no more conflicts as the server and the local device are synchronized.
4. Upon data pulling from the server,

    4.1 no confirmation is required to add items

    4.2 user confirmation is required to remove items

    4.3 user confirmation is required to change an item's priority

5. The user can push his data to the server as soon as he has an account

    5.1 The database will contain one table with logins / passwords

    5.2 The database will contain one table per user filled with his data

6. The application does not poll the server automatically; it only polls before pushing data so that it knows if it needs to pull data
7. Upon pushing, the following procedure applies:

    7.1 MySQL LOCK the user's table to ensure no one else modifies the table concurrently

    7.2 Clear the user's table

    7.3 Fill the user's table with the pushed data

8. The application can be used without connecting with the database server at all; the data can be stored on the local device