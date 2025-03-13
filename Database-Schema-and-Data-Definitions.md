At the core of the database is a series of tables representing access points. These access points are intended to be a general representation of the various accessibility devices we support. Examples of access points include elevators, chair lifts, and door opener buttons.

These are stored in the database using a joined table inheritance structure, managed by SQLAlchemy


https://www.sqlteam.com/articles/implementing-table-inheritance-in-sql-server


https://docs.sqlalchemy.org/en/20/orm/inheritance.html#joined-table-inheritance	


These tables then refer to other tables for other pieces of information such as locations, buildings, images, tags, and other information.


## Data Definitions

### Buildings

Buildings are based on [RIT's building list](https://www.rit.edu/facilitiesmanagement/buildings-maps) (public information, no login needed).

Because we are choosing to store floor numbers and room numbers in the database as integers, Some modifications need to be made to map the information from RIT's list into the database.

#### Building Numbering
Firstly, Starting from a CSV file, containing the building numbers, building names and acronyms, all buildings that share a building number need to be split out into their own rows - even if the building numbers are the same.

Next, a new identifier field should be created. While this field would normally be managed by the database as an auto-incrementing integer, It makes more real world sense to have it be somewhat related to the actual building number.

Because RIT's building numbers may occasionally contain letters, we need to adjust these identifiers to accommodate the letter system without using letters. To do this, start from building one and enter its ID as 10. Continue this pattern where the ID is the building number multiplied by 10 until you get to a building where the ID contains a letter. For these buildings, If multiplying by 10 gives you a building number That is duplicated with a previous entry, simply add one until you have a non-duplicate building number.

For this project, we also chose to remove buildings such as Global Village 300 through 330, All of the annexes, the welcome center, and other buildings that were either not in Henrietta, or we knew to not contain elevators, door buttons, or other accessibility devices.


The benefit of this identifier system means that we could add these buildings back in the future if we needed to, because there is enough space in between to add these identifiers, rather than relying on auto incrementing integer that just slowly drifts further and further away from the true building number As it encounters more buildings that share building numbers.

