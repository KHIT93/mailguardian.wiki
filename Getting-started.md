Welcome to the MailGuardian "Getting Started" guide. We are glad that you have chosen our applicatin to manage your MailScanner deployment. We have made it unbelievably easy to deploy and manage your own professional spam filtering appliance.
For this to be as easy as possible, we have made the below instructions for the more technical parts of the deployment, to ensure that most people can follow along and get started.

This guide will go through the process of installing a single node system. If you want to deploy a system across multiple servers, please the `Getting Started with multi node` page.

## Prerequisites

Before we start deployment of MailGuardian, we need to have some software installed on our system. This guide currently provides instructions for Debian 9 `Stretch`, but we will also provide commands for CentOS 7. In the meantime, you can refer to the below requirements for what to install.
All commands asume that you are executing them as `root`

We will install the following tools on the server(s)

- `nginx`
- `postfix-pgsql`
- `openssl`
- `python3`
- `sudo`
- `MailScanner`

For usage on `CentOS`, you might have to install the `EPEL` repository to get these tools installed on your system.

## Installation of the prerequisites

Next we start by installing the things we can get from the official `Debian` repositories:

```
apt install sudo wget postfix-pgsql python3 python3-setuptools nginx ca-certificates openssl libpng-dev g++
```

Next we install some `Python` tools that we need as well:

```
easy_install3 virtualenv pip
```

## Installation of PostgreSQL

Next we need to install `PostgreSQL`. The application is tested on PostgreSQL 10.x and 11.x, so both will work. We do recommend the latest version to have the best performance and stability.

Regardless of which version you install, we still have to add their `repository`. From the PostgreSQL APT repository Wiki we have to run these commands to get the repository installed on our system:

```
sh -c 'echo "deb http://apt.postgresql.org/pub/repos/apt/ $(lsb_release -cs)-pgdg main" > /etc/apt/sources.list.d/pgdg.list'
wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add -
apt update
```

Next you need to install `PostgreSQL`. We have chosen to install `PostgreSQL 10` below, but you simply have to replace `10` with `11` to install the newer version.

```
apt install postgresql-10 postgresql-sever-dev-10 postgresql-client-10 libpq-dev
```

## Installation of MailScanner

Next, we need to install MailScanner. Go to https://www.mailscanner.info/downloads/ and download the package that you need, onto your server.

For Debian, we will run these command to get the current version 5.1.2-2 of `MailScanner` and install it:

```
wget https://s3.amazonaws.com/msv5/release/MailScanner-5.1.2-2.deb.tar.gz
tar xvzf MailScanner-5.1.2-2.deb.tar.gz
cd MailScanner-5.1.2-2
chmod +x install.sh
./install.sh
```

The installer will ask you some questions and mostly you can just accept the defaults, unless you have a specific requirement to do otherwise. The only question where we need to choose something else is during the question where we are asked which `MTA` we want to use. Here we need to make sure that we choose the number corresponding to `postfix`.


Once the installation has finished, we need to configure the filesystem with the correct permissions, as well as add some folders. We can do this with the following commands:

```
mkdir -p /var/spool/MailScanner/spamassassin/
mkdir /etc/MailScanner/bayes
chown root:mtagroup /etc/MailScanner/bayes
chmod g+rws /etc/MailScanner/bayes
chown -R postfix:mtagroup /var/spool/MailScanner/spamassassin
chown -R postfix:postfix /var/spool/MailScanner/incoming
chown -R postfix:postfix /var/spool/MailScanner/quarantine
chmod -R g+r /var/spool/postfix/{hold,incoming}
```

Some of these commands might give us errors or warnings about files/folders that do not exist, but we can safely ignore them for now.

## Installation of MailGuardian

Now that all the required tools are installed, we can now install `MailGuardian` to our server.

### Creating the system user

On Debian we have an easy way to add a new user. We can simply run the `adduser` command and give it a username.
For simplicity, we will make a user called `mailguardian` and then assign it to the same group as the `Postfix` Mail Transport. This ensures that we do not have problems with permissions later on.

```
adduser mailguardian
usermod -a -G mtagroup mailguardian
```

When `adduser` is executed, you will be asked some questions and you also have to set a password. We encourage you to set a strong and hard to guess password.

### Installing required Perl modules

For `MailScanner` to work properly with `MailGuardian`, we have to install some modules for `Perl`. This can be done easily with the `cpan` command:

```
cpan -i CPAN
cpan -i Data::Dumper
cpan -i Data::UUID
cpan -i HTTP::Date
cpan -i DBI
cpan -i DBD::Pg
cpan -i Encoding::FixLatin
cpan -i Digest::SHA1
cpan -i Mail::ClamAV
cpan -i Mail::SpamAssassin::Plugin::SPF
cpan -i Mail::SpamAssassin::Plugin::URIDNSBL
cpan -i Mail::SpamAssassin::Plugin::DNSEval
```

### Download MaiLGuardian

Now that we are ready for installation of MailGuardian, we need to download it. In this guide we will deploy it using `git` as it makes it very easy to switch to a newer version once they are released.

First we need to make sure that we have `git` installed:

```
apt install git
```

Next we have to clone the `repository` from GitHub. Start by logging in as your newly created user. If you are currently logged in as `root` it can be done easily by running

```
su - mailguardian
```

Once logged in, we clone the `repository` from GitHub to our server

```
git clone https://github.com/khit93/mailguardian.git
```

This should now have created a new folder called `mailguardian`.

Next change into this folder and now we need to choose our version

```
cd ~/mailguardian
```

To see the available version you can run

```
git tag -l
```

This should show you all the versions that are available

```
1.0.0
1.0.0-alpha.1
1.0.0-alpha.2
1.0.0-alpha.3
1.0.0-beta.1
1.0.0-beta.2
1.0.0-rc.1
1.0.0-rc.2
1.0.0-rc.3
1.1.0
1.1.1
1.2.0
1.3.0
```

We will choose to use version `1.3.0`, which is currently our latest release. Choose your version with this command and replace `1.3.0` with the version you would like to use

```
git checkout 1.3.0
```

### Install the required Python libraries and tools

In order for MailGuardian to work, we have to install some libraries and tools that are required by MailGuardian.

In order to prevent conflicts with other tools you might install for management or monitoring, we will create a `virtual environment`, which is an isolated location for the tools and libraries that will be used by MailGuardian.

```
virtualenv -p python 3 /home/mailguardian/mailguardian
```

Replace `/home/mailguardian/mailguardian` with the path to where you have downloaded the `MailGuardian` sourcecode to. If you have followed along until now, then you have use the command above as that will be the correct location.

Next we can actually install the libraries and tools we need

```
cd /home/mailguardian/mailguardian
source bin/activate
pip install -r requirements.txt --upgrade
```

### Initial setup of MailGuardian
MailGuardian has to be installed in two steps. The first step is to run a tool to correctly configure your server. The next step is a setup guide in the browser and we will get back to that later

#### Run the installation tool

First we have to get to a state where we can run adminstrative commands. If you had previously logged in as `mailguardian` using `su - mailguardian`, then you can simply type `exit` and you will be back as the `root` user.

Then you change into the location of your `MailGuardian` sourcecode and enter the isolated environment

```
cd /home/mailguardian/mailguardian
source bin/activate
```

Next run the installation tool

```
python install.py
```

The tool will ask you a series of questions to correctly configure the webserver and set up a secure connection using an SSL certificate.

At the end of the questions, the tool will generate a series of security parameters and this can take up to 45 minutes depending on your hardware configuration

Since we do not have the files for the user interface in a precompiled state, we have to do this manually.
```
curl -sL https://deb.nodesource.com/setup_11.x | bash -
apt install nodejs
su - mailguardian
cd /home/mailguardian/mailguardian
npm install && npm run prod
```

The last thing that we need to do before we can open our favorite web browser and finish the configuration, is to `reload` the configuration files for `nginx`.

To ensure that our configurations are correct and that all certificate files are stored in the correct locations, we first run `nginx -t` and if no errors show, then we run `systemctl reload nginx`.

#### Configuration of cronjobs

`MailGuardian` relies on some scheduled tasks to operate correctly and stay optimized. You can either manually enter these in the `crontab` or you can let the application do it for you with `python src/manage.py setup_cron`. The automated method using the `setup_cron` command will try to do it correctly, but might still get it wrong if you have a special configuration or some other software on your server.

Log back in as `mailguardian` with `su - mailguardian` and then run the commands required to set up the scheduled tasks

```
cd /home/mailguardian/mailguardian
source bin/activate
python src/manage.py setup_cron
```

#### Finishing the setup in the browser

Now that we are finished with the required setup on the server, we can connect using our favorite supported web browser and finalize the configuration

Go to the URL/hostname of your server and you will redirected to the setup wizard. Follow the instructions on the screen and we are done

### Configure postfix

Once the application is fully configured, you need to copy some files to `/etc/postfix` and make some configuration changes to `/etc/postfix/main.cf`.

Copy the `pgsql-transport.cf` from `/home/mailguardian/mailguardian/configuration/examples/postfix` to `/etc/postfix` with `cp /home/mailguardian/mailguardian/configuration/examples/postfix/pgsql-transport.cf /etc/postfix/pgsql-transport.cf`

Then add the following lines to the bottom of `/etc/postfix/main.cf`

```
header_checks = regexp:/etc/postfix/header_checks
relay_domains = proxy:pgsql:/etc/postfix/pgsql-transport.cf
transport_maps = proxy:pgsql:/etc/postfix/pgsql-transport.cf
```

Next edit `/etc/postfix/pgsql-transport.cf` to match the credentials for your `PostgreSQL` installation and corresponding database.

If you wish to also allow SMTP relays, you can copy `home/mailguardian/mailguardian/configuration/examples/postfix/pgsql-mynetworks.cf` to `/etc/postfix/pgsql-mynetworks.cf` and edit the `PostgreSQL` credentials and corresponding database as well.

Then add this to your `/etc/postfix/main.cf` on the same line as `mynetworks = ...`

```
, proxy:pgsql:/etc/postfix/pgsql-mynetworks.cf
```

Finally create `/etc/postfix/header_checks` and insert this into the file:

```
/^Received:/ HOLD
```

Then restart `postfix` with `systemct restart postfix`

### Configuration of MailScanner

At the moment, `postfix` should be delivering mail to `MailScanner`, which is scanning the messages according the the default configuration options. This means that nothing is happening.

We need to fix that, don't we?

First copy `MailGuardianConf.pm` from `/home/mailguardian/mailguardian/perl` to `/usr/share/MailScanner/perl/custom`
```
cp /home/mailguardian/mailguardian/perl/MailGuardianConf.pm /usr/share/MailScanner/perl/custom/MailGuardianConf.pm
```

Next edit `/usr/share/MailScanner/perl/custom/MailGuardianConf.pm` to match your credentials for the PostgreSQL database.

Then we need to create a link between the remaining files and MailScanner. The easiest way, so that you always have the latest version of the files, is to create a `symlink`.

```
ln -s /home/mailguardian/mailguardian/perl/MailGuardian.pm /usr/share/MailScanner/perl/custom
ln -s /home/mailguardian/mailguardian/perl/SQLBlackWhiteList.pm /usr/share/MailScanner/perl/custom
ln -s /home/mailguardian/mailguardian/perl/SQLSpamSettings.pm /usr/share/MailScanner/perl/custom
```

Next open `/etc/MailScanner/MailScanner.conf` and add/update the following settings:

```
Always Looked Up Last = &MailGuardianLogging
Run As User = postfix
Run As Group = postfix
Detailed Spam Report = yes
Quarantine Whole Message = yes
Quarantine Whole Messages As Queue Files = no
Include Scores In SpamAssassin Report = yes
Incoming Work User = postfix
Incoming Work Group = mtagroup
Incoming Work Permissions = 0660
Quarantine User = postfix
Quarantine Group = mtagroup
Quarantine Permissions = 0644
Is Definitely Not Spam = &SQLWhitelist
Is Definitely Spam = &SQLBlacklist
Use SpamAssassin = &SQLNoScan
Required SpamAssassin Score = &SQLSpamScores
High SpamAssassin Score = &SQLHighSpamScores
Incoming Queue Dir = /var/spool/postfix/hold
Outgoing Queue Dir = /var/spool/postfix/incoming
MTA = postfix
SpamAssassin User State Dir = /var/spool/MailScanner/spamassassin
```

Next we need to enable `MailScanner`, so that the server will actually start doing some work. Edit `/etc/MailScanner/defaults`and set `run_mailscanner=0` to `run_mailscanner=1` 

Next we configure the `Bayesian` Database by adding/updating the following in `/etc/MailScanner/spamassassin.conf`

```
bayes_path /etc/MailScanner/bayes/bayes
bayes_file_mode 0660
```

Also in `/etc/MailScanner/spamassassin.conf`, add this line to enabled database managed rules:

```
include /home/mailguardian/mailguardian/configuration/SpamAssassin/rules.spamassassin.conf
```

Then run these commands:

```
mkdir /etc/MailScanner/bayes
chown postfix:mtagroup /etc/MailScanner/bayes
chmod g+rws /etc/MailScanner/bayes
```

If `Bayesian` database data already exists for `root`, then we copy it over:

```
 cp /root/.spamassassin/bayes_* /etc/MailScanner/bayes
 chown postfix:mtagroup /etc/MailScanner/bayes/bayes_*
 chmod g+rw /etc/MailScanner/bayes/bayes_*
```

Next we verify the configuration files and functionality of `SpamAssassin` with `spamassassin -D -p /etc/MailScanner/spamassassin.conf --lint`

Then run `MailScanner --lint` to make sure that MailScanner is also working as expected

Lastly restart `MailScanner` with `systemctl restart mailscanner`