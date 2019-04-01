Pretty much all the admin functionality we want is covered by Voyager, we just need to be sure to set it up properly.

After you do a migrate:fresh you need to run the Voyager seeder:
php artisan db:seed --class=VoyagerDatabaseSeeder

And create an admin user:
php artisan voyager:admin your@email.com --create

The next step is to create BREAD for the comments and reviews tables, I made the approved column a checkbox, just set it to checkbox in the BREAD section and use the following code in the field to the right:

{
    "on": "1",
    "off": "0",
    "checked": false
}

This means moderators and admins can edit a comment/review and just check the approved box to approve it.

Finally I suggest adding a moderator role in Voyager that has access to browse admin full access to reviews/comments.

//CHRISTIAN BLOM