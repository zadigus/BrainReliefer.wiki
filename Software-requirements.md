# Definitions
1. An item is either an intrant or an action.
# Requirements
1. The user can 
* Add an item
* Remove an item
* Update an item's priority
2. Item edition is not allowed. In order to modify an item, the user needs to delete it an create a new item with the desired data. 
3. Before pushing data to the server, the application pulls it from the server. After pulling the data from the server, there can't be no more conflicts.
4. Upon data pulling from the server,
* no confirmation is required to add items
* user confirmation is required to remove items
* user confirmation is required to change an item's priority
5. 