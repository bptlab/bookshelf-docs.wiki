## Preparation
1. Follow the [instructions](https://github.com/bptlab/bookshelf-docs/wiki/Deploying-All-Systems) to setup all BPT systems.
1. Have an unknown tag (not registered in Goodstag) ready to register a user and an unmapped tag (registered in Goodstag, but not mapped to a product).

## Creating users
1. You must have a running case instance for this.
1. Under `frontend/add-user`, enter the user information.
1. Then hit `Create user`.
1. After that, scan the tag on the UHF scanning device.
1. In Goodstag, you should now see the created tag and the new user as a product in the catalogue.

## Adding books and renting them.
1. Under `frontend` show that your desired book is not `in stock` or `rented`. Click `Wish Book`.
1. Type in book title, the books are fetched from the `Google Products API`. 
1. On the book card, click `Wish Book`. After reload, explain Case Start Trigger mechanism.
1. Explain Book Object <-> Enabled Activities, `Approve book`, `Order book`. 
1. Let assistant bring book.
1. Switch to Chimera, show dataobjects, enabled activities, current fragment.
1. In Frontend, click `Attach & Scan Tag`, do it! Show what happens in Chimera and results in Goodstag (newly created Book in catalogue, mapped tag).
1. `Shelve book`
1. Use user card to login (and execute workaround `Test` task within 30 seconds). 
1. Scan book. The book object should now be in state `rented`. 