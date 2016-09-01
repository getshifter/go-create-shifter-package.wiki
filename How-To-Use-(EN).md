# Step 1: Work on your PC (local)
1. Create **wordpress** directory or folder in Desktop or working directory;
    ![wordpress folder created on Desktop](img/img-001.png)
2. Download **create-shifter-package** from [official site](https://github.com/megumiteam/go-create-shifter-package);
    ![Downloaded **create-shifter-package** on Desktop](img/img-002.png)
3. Put **create-shifter-package** into **wordpress** folder;
    ![Move **create-shifter-package** from Desktop to wordperss](img/img-003.png)


# Step 2: Work on your server (remote)

## Step 2-1: Get your WordPress' Database file
1. Download database file (sql file) from phpMyAdmin or wp-cli
    Contact the support of your hosting company to know how to download database file from phpMyAdmin or wp-cli;
    ![Downloaded your site's Database file](img/img-004.png)
2. Do not compress to zip, tar.gz or any type of compression when you download it;
    Simply download **.sql** file without compress it.
    ![Downloaded your site's Database file](img/img-005.png)
3. Rename downloaded sql file to **wp.sql**;
    ![Rename your site's Database file to wp.sql](img/img-006.png)
    ![Rename your site's Database file to wp.sql](img/img-007.png)
    ![Rename your site's Database file to wp.sql](img/img-008.png)
4. Put renamed **wp.sql** file into **wordpress**;
    ![Move wp.sql file into wordpress folder](img/img-009.png)

## Step 2-2: Get all of your WordPress' files
1. Connect to your server through FTP, SFTP, SSH or file browser on cPanel on your hosting;
2. Download your WordPress' folder which contains wp-config.php file, wp-admin folder, wp-content folder and any other files or folders of WordPress core;
    ![Downloaded WordPress folder into Desktop](img/img-010.png)
    ![Downloaded WordPress folder into Desktop](img/img-011.png)
3. Rename downloaded WordPress folder to **webroot**;
    ![Rename  WordPress folder as webroot](img/img-012.png)
    ![Rename  WordPress folder as webroot](img/img-013.png)
    ![Rename  WordPress folder as webroot](img/img-014.png)
4. Put renamed **webroot** folder into **wordpress** folder;
    ![Move webroot folder into wordpress folder](img/img-015.png)
    ![Move webroot folder into wordpress folder](img/img-016.png)
    ![Move webroot folder into wordpress folder](img/img-017.png)

# Step 3: Work on your PC (local)
When you open **wordpress** folder, you'll see downloaded and renamed folder and files in it.
Like the following tree:
![File tree of wordpress folder](img/img-018.png)
```
wordpress (created folder at step 1)
   ├── create-shifter-package
   ├── wp.sql (Downloaded and renamed WordPress' database file at step2-1)
   └── webroot (Downloaded and renamed WordPress' folder at step2-2)
       ├── index.php
       ├── license.txt
       ├── local-config.php
       ├── local-salt.php
       ├── readme.html
       ├── wp-activate.php
       ├── wp-admin
       ├── wp-blog-header.php
       ├── wp-comments-post.php
       ├── wp-config-sample.php
       ├── wp-config.php
       ├── wp-content
       ├── wp-cron.php
       ├── wp-includes
       ├── wp-links-opml.php
       ├── wp-load.php
       ├── wp-login.php
       ├── wp-mail.php
       ├── wp-settings.php
       ├── wp-signup.php
       ├── wp-trackback.php
       └── xmlrpc.php
```

1. Double click the **create-shifter-package** to create the shifter package;
    ![Double click create-shifter-package](img/img-019.png)
2. The **create-shifter-package** creates zip archive: **wordpress.zip** which contains **wp.sql** and **webroot**;
    ![Created Shifter Package](img/img-020.png)
    ![Created Shifter Package](img/img-021.png)
3. Upload **wordpress.zip** file to the Shiter from dashboard of the Shifter
    ![Created Shifter Package](img/img-022.png)


# If you failed to create wordpress.zip
create-shifter-package cannot create the zip archive.
- Please check files and folder name.
- The folder which contains all of WordPress files should be **webroot**.
- The exported Wordpress' SQL file should be **wp.sql**.
- The folder which contents both of above should be **wordpress**.
- If you name these file or folder different, please rename them and double click **create-shifter-package** again to create zip archive.

```
$ /Users/AMIMOTO/Documents/wordpress/create-shifter-package_darwin_amd64 ; exit;
2016/08/30 19:22:04 Working in /Users/AMIMOTO/Documents/wordpress
2016/08/30 19:22:04 Missing Some Files !!
2016/08/30 19:22:04 Showing Help message...

==> Put files below and please retry.

=============================================
./
├── create-shifter-package[.exe]
├── webroot/
│   ├── wp-admin/
│   ├── wp-content/
│   ├── wp-includes/
│   ├── (All WordPress Files......)
│   ├── index.php
│   ├── wp-activate.php
│   ├── wp-blog-header.php
│   ├── wp-comments-post.php
│   ├── wp-config.php
│   └── xmlrpc.php
└── wp.sql (dumped from mysql)
=============================================
```
