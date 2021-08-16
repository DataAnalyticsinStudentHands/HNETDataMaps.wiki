## Additional setup notes for developers.

If setting up DB on a new device, you MUST have the same indexes the production server has. These are the current schema for site indexes:

NOTE: If it is just _id_, then it isn't indexed by us. MongoDB auto indexes on _id_