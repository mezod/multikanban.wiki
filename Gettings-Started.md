Welcome to the multikanban wiki!

This is my attempt at a gettings started page on the wiki, the following is how I got MultiKanBan working:

_Note: I'm using Ubuntu 14 for this installation, although this should work with other similar distributions._

1. sudo apt-get install npm apache2 php5 git unzip -y
2. cd /var/www/html
3. rm index.html
4. git clone https://github.com/mezod/multikanban.git
5. npm install
6. npm install -g bower
7. bower install
8. I then moved the app folder to the root server directory (/var/www/html/)
9. I created a folder in /app/scripts/**vendor**, vendor being the folder I created.
10. I then moved the bower_components to the newly created vendor folder.
11. I then edited the following line in app/index.html
```HTML
<link rel="stylesheet" media="screen" href="/multikanban/app/styles/styles.css" type="text/css" />
```
to be
```HTML
<link rel="stylesheet" media="screen" href="styles/styles.css" type="text/css" />
```
and
```HTML
<script data-main="/multikanban/app/scripts/main.js" src="/multikanban/app/scripts/vendor/requirejs/require.js"></script>
```
to be
```HTML
<script data-main="scripts/main.js" src="scripts/vendor/requirejs/require.js"></script>
```
