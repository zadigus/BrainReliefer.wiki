# Definitions
1. An item is either an intrant or an action.
# Requirements
## Core functionalities
1. The user can 

    1.1 Add an item

    1.2 Remove an item

    1.3 Update an item's priority

2. Item edition is not allowed; in order to modify an item, the user needs to delete it and create a new item with the desired data.

3. The following lists are provided by the application:

    3.1 New Intrants

    3.2 References

    3.3 Incubated Intrants

    3.4 Projects

    3.5 Next Actions

4. The application manages its own agenda

## Remote data backup
### MySQL Database
1. The application can be used without connecting with the database server at all; the data can be stored on the local device
2. The user can push his data to the server as soon as he has an account

    2.1 The database will contain one table with logins / passwords

    2.2 The database will contain one table per user filled with his data

3. The application does not poll the server automatically; it only polls before pushing data so that it knows if it needs to pull data
4. Before pushing data to the server, the application pulls it from the server. After pulling the data from the server, there can't be no more conflicts as the server and the local device are synchronized.
5. Upon data pulling from the server,

    5.1 no confirmation is required to add items

    5.2 user confirmation is required to remove items

    5.3 user confirmation is required to change an item's priority

6. Upon data pushing, the following procedure applies:

    6.1 MySQL LOCK the user's table to ensure no one else modifies the table concurrently

    6.2 Clear the user's table

    6.3 Fill the user's table with the pushed data

### Agenda
1. The agenda is automatically synchronized with the database server as it is filled with the items' data
2. The application's own agenda can be synchronized with broadly used agendas (e.g. Google Calendar, iCalendar)