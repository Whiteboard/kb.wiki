# Checklists for Whiteboard processes

**Purpose: to create a maintainable, repeatable, bite-sized process lists to reduce error rates and increase measurability across disciplines on our team.**

### Setting up a new computer

- First things first: install Apple's developer tools. These come with XCode typically, but [here's a list of downloads](https://developer.apple.com/downloads/) just in case.
- Install [Homebrew](http://brew.sh/)
- [Install RVM](https://rvm.io/) if you're doing anything Ruby related
- [Setup your LAMP stack](http://coolestguidesontheplanet.com/get-apache-mysql-php-phpmyadmin-working-osx-10-10-yosemite/)
- Get your local sites run on arbitrary .dev domains, using something like this in your <username>.conf file:

```apache
Alias /phpmyadmin /usr/local/share/phpmyadmin
  <Directory /usr/local/share/phpmyadmin/>
    Options Indexes FollowSymLinks MultiViews
    AllowOverride All
    Order allow,deny
    Allow from all
  </Directory>
<VirtualHost *:80>
ServerName dev
  DocumentRoot /Users/JonathanCutrell/Sites
  VirtualDocumentRoot /Users/JonathanCutrell/Sites/%-2
  UseCanonicalName Off
  <Directory "/Users/JonathanCutrell/Sites/*">
    AllowOverride All
    Order allow,deny
    Allow from all
  </Directory>
</VirtualHost>
```

- Consider modifying your [dotfiles](https://github.com/mathiasbynens/dotfiles) to make some defaults better
- Set up [Backblaze](https://www.backblaze.com/)
- Install [Slack](http://slack.com)
- Install [Chrome](https://www.google.com/chrome/)
- Make sure Git is installed and up to date. Try `git -v`, and then check out gitscm to see if it's old.
- Install [Postgres.app](http://postgresapp.com/)
- Install the [Heroku CLI](https://devcenter.heroku.com/articles/heroku-command), also called the "toolbelt"
- Install [Transmit](https://panic.com/transmit/) for SFTP, FTP, and S3 transfers
- Install [NodeJS](https://nodejs.org/), which comes with NPM.
- [Generate a keypair and add it to GitHub](https://help.github.com/articles/generating-ssh-keys/).

_Note: Having issues with your sites directory not working? Make sure you uncomment the line that includes your user conf. It's commented out by default. `httpd-userdir.conf` - there's a line that includes the `users/*.conf` from your apache configs._

### Pair Programming Session

- To-Do

### Code Review Session

- To-Do

### Go-live for the first time

- to-do

### Pushing new features

- to-do

### WordPress new project initiation

- to-do

### Static new project initiation

- to-do

### Rails new project initiation

- to-do

### D&D Pre-Handoff Meeting

### D&D Post-Handoff Meeting

### D&D Mid-dev Informal Meetings

### D&D Pre-Launch Meeting