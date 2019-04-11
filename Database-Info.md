Database name suggestion: imdb_clone

ERD Draft - [Link to Lucidchart](https://www.lucidchart.com/documents/edit/669bd813-50f9-4ddf-9b4e-73d94ec19b09/0) - Register for a free account if you don't have one already

After you cloned down the repo you need to run the Voyager seeder:
php artisan db:seed --class=VoyagerDatabaseSeeder

And create an admin user:
php artisan voyager:admin your@email.com --create

**The next step is to create BREAD for the comments and reviews tables in voyager,** I made the approved column a checkbox, just set it to checkbox in the BREAD section and use the following code in the field to the right:

{
    "on": "1",
    "off": "0",
    "checked": false
}

This means moderators and admins can edit a comment/review and just check the approved box to approve it.