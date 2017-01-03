This wiki documents the "Manage Billets" tab in the AF Talent Marketplace. 

This page is controlled by three files: 

* `billets/manage.php`
* `billets/yesbillets.php`
* `billets/table.php`

The page load begins by checking the status of `$_SESSION["isOwner"]`. If true, the page then `include`s `billets/yesbillets.php`.

This page then queries the `billetOwners` table for the billets assigned to the user, and populates a drop-down menu with those billets. Based on the selection in this drop down menu, the page then includes `billets/table.php` and populates it with the data currently in the `billetData` and `billetDescs` tables.

The file `billets/table.php` is dual-purpose: when non-editable, it displays billet information to Airmen, and when editable, it allows billet owners to modify their billet's attributes.

When the position owner clicks "submit", the data are submitted via a POST request to `billets/upload.php`. This file verifies that the current user is the owner of the billet, and then iterates over the `$_POST` dictionary to insert the values into the appropriate table (either `billetData` or `billetDescs`).