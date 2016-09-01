# Step 1: PC 側 (ローカル側) での作業
1. 作業しやすい場所に **wordpress** というフォルダを作成してください;
    ![wordpress folder created on Desktop](img/img-001.png)
2. [公式サイト](https://github.com/megumiteam/go-create-shifter-package)より 環境にあった **create-shifter-package** をダウンロードしてください
    ![Downloaded create-shifter-package on Desktop](img/img-002.png)
3. ダウンロードした **create-shifter-package** を **wordpress** へ入れてください
    ![Move **create-shifter-package** from Desktop to wordperss](img/img-003.png)


# Step 2: 引っ越し元サーバ側 (リモート側) での作業
## Step 2-1. WordPress の DB の入手
1. phpMyAdmin や wp-cli 等で  WordPress のデータベース(SQL)をダウンロードしてください
    (データベースファイルのダウンロード方法はご利用のホスティング会社へご相談ください);
    ![Downloaded your site's Database file](img/img-004.png)
2. ダウンロードの際は zip や tgz 等への圧縮はせず、 sql のままダウンロードしてください;
![Downloaded your site's Database file](img/img-005.png)

3. ダウンロードした  WordPress のデータベースファイルのファイル名を **wp.sql** へ変えてください;
    ![Rename your site's Database file to wp.sql](img/img-006.png)
    ![Rename your site's Database file to wp.sql](img/img-007.png)
    ![Rename your site's Database file to wp.sql](img/img-008.png)

4. **wp.sql** を **wordpress** フォルダの中へ入れてください;
    ![Move wp.sql file into wordpress folder](img/img-009.png)

## Step 2-2. WordPress の 本体 の入手
1. SFTP や FTP でサーバへ接続してください;
2. index.php や wp-config.php、wp-admin フォルダが入っているフォルダをそのままダウンロードしてください;
    ![Downloaded WordPress folder into Desktop](img/img-010.png)
    ![Downloaded WordPress folder into Desktop](img/img-011.png)

3. ダウンロードしたフォルダのフォルダ名を **webroot**  へ変えてください;
    ![Rename  WordPress folder as webroot](img/img-012.png)
    ![Rename  WordPress folder as webroot](img/img-013.png)
    ![Rename  WordPress folder as webroot](img/img-014.png)
4. **webroot** フォルダを **wordpress** の中へ入れてください;
    ![Move webroot folder into wordpress folder](img/img-015.png)
    ![Move webroot folder into wordpress folder](img/img-016.png)
    ![Move webroot folder into wordpress folder](img/img-017.png)
# Step 3: PC 側 (ローカル側) での作業
ここまでの作業で **wordpress** フォルダの中はこのようになっています:
![File tree of wordpress folder](img/img-018.png)

```
wordpress (フォルダ)
   ├── create-shifter-package
   ├── wp.sql (ダウンロードした WordPress のデータベースファイル)
   └── webroot (ダウンロードした WordPress のフォルダ)
       ├── index.php
       ├── license.txt
       ├── local-config.php
       ├── local-salt.php
       ├── readme.html
       ├── wp-activate.php
       ├── wp-admin (フォルダ)
       ├── wp-blog-header.php
       ├── wp-comments-post.php
       ├── wp-config-sample.php
       ├── wp-config.php
       ├── wp-content (フォルダ)
       ├── wp-cron.php
       ├── wp-includes (フォルダ)
       ├── wp-links-opml.php
       ├── wp-load.php
       ├── wp-login.php
       ├── wp-mail.php
       ├── wp-settings.php
       ├── wp-signup.php
       ├── wp-trackback.php
       └── xmlrpc.php
```

1. この状態で **create-shifter-package**　をダブルクリックしてください;
    ![Double click create-shifter-package](img/img-019.png)
2. **wp.sql** と **webroot** が圧縮され、**webroot.zip** というファイル名で zip ファイルが作成されます;
    ![Created Shifter Package](img/img-020.png)
    ![Created Shifter Package](img/img-021.png)
3. **webroot.zip** をダッシュボードからアップロードしてください。
    ![Created Shifter Package](img/img-022.png)


# zip ファイルが生成されない場合
作成されたフォルダやファイル名が手順に掲載されているフォルダ名やファイル名と違う場合、次のようなエラー表示されて zip ファイルが作成されません。

このような場合は、表示されるツリーをご参照いただき、フォルダ名・ファイル名を変更し、再度 **create-shifter-package** をダブルクリックして zip ファイルを作成してください。

- ファイル名とフォルダ名を確認してください
- WordPress のファイルを格納するフォルダ名は **webroot** としてください
- WordPress のデータベースファイル名は **wp.sql** としてください.
- **webroot** フォルダと **wp.sql** ファイルを格納するフォルダ名は **wordpress** としてください.

```
$ /Users/AMIMOTO/Documents/wordpress/go-create-wp-archive_darwin_amd64 ; exit;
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
