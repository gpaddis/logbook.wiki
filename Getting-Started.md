**Logbook** is a web application for counting the user visits in small public institutions (e.g. libraries, museums).
You can create your own categories, register the visits in real time or add them later via an input form, display the statistics, export the visits in CSV, and so on.

## Creating the administrator account
With a fresh installation, you have to create an admin account in order to start using the application. Visit the route `/register-admin` to display the form for the creation of the account. **Be careful:** this route is only available with a fresh install, so make sure you keep the admin password in a safe place and write your email address correctly. After the first admin account is registered, the route is disabled and you can only create other user accounts from within the application (admin accounts as well!).

Once you're done, you will be automatically logged in.

## Creating new user categories
Before you start recording the visits, you have to create the appropriate user categories for your needs. Click on the link `Categories` in the navigation bar, then save the categories you need.

You have several options available:
* Category Name: will be displayed everywhere in the system.
* Abbreviation: will be displayed when there's little space available on screen, e.g. in the form `Update the Logbook`.
* Status: can be "active" or "inactive". An inactive category won't be displayed in the live counter. You might want to edit this later if you decide to record the visits according to different user categories.
* Level: a "primary" category is always displayed in the live counter, while a "secondary" category is hidden by default and you have to click on "Toggle secondary categories" in order to see it. This is useful to save space on screen if you seldom receive visits from a specific user category.
* Note: you can write any comments you want for internal use in this fields (e.g. "We deactivated this category on...").

**Note**: You cannot delete a category after you've created it. You can only deactivate it.