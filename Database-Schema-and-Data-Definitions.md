At the core of the database is a series of tables representing access points. These access points are intended to be a general representation of the various accessibility devices we support. Examples of access points include elevators, chair lifts, and door opener buttons.

These are stored in the database using a joined table inheritance structure, managed by SQLAlchemy


https://www.sqlteam.com/articles/implementing-table-inheritance-in-sql-server


https://docs.sqlalchemy.org/en/20/orm/inheritance.html#joined-table-inheritance	


These tables then refer to other tables for other pieces of information such as locations, buildings, images, tags, and other information.

![CampusPulse Access DB](https://github.com/user-attachments/assets/0aca776d-711c-4478-9bce-117e05311840)

![UML diagram](https://github.com/user-attachments/assets/90c9cfc3-c7e9-47bf-8a51-5bb689add12f)


## Data Definitions

### Buildings

Buildings are based on [RIT's building list](https://www.rit.edu/facilitiesmanagement/buildings-maps) (public information, no login needed).

Because we are choosing to store floor numbers and room numbers in the database as integers, Some modifications need to be made to map the information from RIT's list into the database.

#### Building Numbering
Firstly, Starting from a CSV file, containing the building numbers, building names and acronyms, all buildings that share a building number need to be split out into their own rows - even if the building numbers are the same.

Next, a new identifier field should be created. While this field would normally be managed by the database as an auto-incrementing integer, It makes more real world sense to have it be somewhat related to the actual building number.

Because RIT's building numbers may occasionally contain letters, we need to adjust these identifiers to accommodate the letter system without using letters. To do this, start from building one and enter its ID as 10. Continue this pattern where the ID is the building number multiplied by 10 until you get to a building where the ID contains a letter. For these buildings, If multiplying by 10 gives you a building number That is duplicated with a previous entry, simply add one until you have a non-duplicate building number.

For this project, we also chose to remove buildings such as Global Village 300 through 330, All of the annexes, the welcome center, and other buildings that were either not in Henrietta, or we knew do not contain elevators, door buttons, or other accessibility devices.


The benefit of this identifier system means that we could add these buildings back in the future if we needed to, because there is enough space in between to add these identifiers, rather than relying on auto incrementing integer that just slowly drifts further and further away from the true building number As it encounters more buildings that share building numbers.

### Locations
The locations table builds on this building's table to identify a specific room. This room information is needed to effectively report broken devices to RIT's help desk form, which expects a room number to be provided.

In addition to a reference to the building and an internal Auto-incrementing identifier, location entries in the database also have fields for floor number, room number, nickname, Whether or not the location is outside, GPS information (for map display) and an additional information field for notes.

#### Room and floor numbering
Because the room number and floor number are stored as integers, we again have to make some changes relative to the existing room numbering system To account for certain edge cases.

RIT uses letters to denote floors below the ground, such as A and B, as used for rooms within the tunnel system.

These need to be converted to integers to ensure they can be entered into the database.

Since the room and floor number are stored separately, the floor number (the first digit) needs to be split off from the room number.

these split room numbers are entirely integers already, and need no conversion beyond existing string to integer conversion.

Floor numbers for any room above or at ground level also require no special conversion.


If a floor number (the first digit of the overall rit room number) is below ground, then it needs to be converted to a negative number, indicating how far below the ground it is. For example, A becomes negative 1.

There are also a couple of special case numbers, Notably, floor 0. This is used to handle elevators, which often exist on multiple floors and would otherwise require multiple location entries, which would be a lot of additional database work for minimal benefit.

Other special case values might exist in the code but should be incredibly rare and should take values lower than -10 to avoid conflicts with anything else.


#### Map Locations
To enable locations to be displayed on the map, we also need a way of storing the GPS location to associate with each access point.

This is done by storing the latitude and longitude with five decimal places of precision. Integer values are used at the database layer for simplicity, and a simple multiply or divide operation is performed when inserting or querying data so that the map can be provided with the proper values.



### Status values
In order to be able to track the status of each access point over time, a new database table is needed to store the status values. This allows each value to be stored with its own time stamp, notes, and reference to an existing access point, and allows queries for the current status to be made easily simply by sorting the status values by time filtering by access point and selecting the most recent value.


This also allows for deeper analysis to be done across all of the data, such as quantifying how long it takes each type of access point to be fixed.

In addition to the field mentioned above, the status value itself is stored as both an integer and a string.

The integer component of this status denotes the general type, such as "broken" "fixing" "possibly fixed" "actually fixed" and "unknown". These types can be mapped to colors in the UI portions of the site to quickly convey the status.

The string component of the status allows for a small amount of text to be passed to provide more detail. For example, if an elevator is waiting for parts to be delivered. It's status could be set to the value for “in progress” with the text being set to “parts ordered” resulting in a user interface with a yellow or orange background and the text “parts ordered”.

While these values will likely be set from a predetermined list, the database is not designed to enforce the use of this list, enabling future flexibility in case other status types are needed.

This also helps ensure that private information is less likely to be shared publicly by limiting the text in the status to a very short space in the user interface and thus requiring system admins to pick short values to be displayed rather than including long paragraphs as would likely be the case for a general notes field.
