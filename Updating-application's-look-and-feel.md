Let's work a bit on the applications's look and feel.

**1.** We might have incorrect plural forms in the main menu like _"Purchase Orders**es**"_ or _"Order Details**es**"_. This happen because we have missed the corresponding table or entity when where correcting their names to the singular grammar form on the previous steps. Or, maybe we didn't want to rename the tables at all... But no worries, there an easy way to rename these menu items... Just open the main menu editor and enter the correct spelling for appropriate menu lines.

![cuba-09-update-web-menu](images/cuba-09-update-web-menu.png)

**2.** Let's replace the old-looking main menu on the top with the modern responsive side menu. This can be done extremely easily. We just need to add a new main screen to the application. 

Open CUBA studio, go to **Generic UI** section in it and add **Main window with responsive side menu** to the Web module. New UI changes should be hot deployed to your web server. Logout the application and login back to see the changes.

![adding-main-menu](images/adding-main-menu.png)

**3.** Now, it's time to do some branding - change logo and welcome message on the login screen, change favicon, application name etc...
The detailed steps of how to do that could be found [here](https://doc.cuba-platform.com/manual-6.6/web_theme_extension.html).

![northwind-cuba-app](images/northwind-cuba-app.png)

[next →](Further-development)