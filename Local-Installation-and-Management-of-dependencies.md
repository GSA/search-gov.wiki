As mentioned in the README, we recommend using Docker for installing and running dependencies. The instructions below are based on our older workflow, requiring local installation of each package and service.

## Ruby

We recommend using [RVM](https://rvm.io/) to install and manage local Rubies. You will need the version of Ruby specified in `.ruby-version`. Verify that your path points to the correct version of Ruby:

    $ ruby -v

You should see output similar to the following:

    ruby 2.5.5p157 (2019-03-15 revision 67260) [x86_64-darwin18]

## Homebrew
We recommend using [Homebrew](https://brew.sh/) for local package installation on a Mac.

## Packages

The [cld3](https://github.com/akihikodaki/cld3-ruby) gem, which we use for language detection, depends on Google's
[protocol buffers](https://developers.google.com/protocol-buffers/) and
a C++ compiler:

    brew install gcc
    brew install protobuf

## Gems

For Rails 5, we use bundler; you should be able to get all the rest of the gems needed for this project like this:

    gem install bundler
    bundle install

## Database

Install MySQL 5.6.x using Homebrew:
```
$ brew update
$ brew search mysql
```
The output should include `mysql@5.6` listed under `Formulae`.
```
$ brew install mysql56
```

Follow the instructions provided by Homebrew during installation.

Add the following to your database server's my.cnf file (normally located at `/usr/local/etc/my.cnf`):

```
[mysqld]
innodb_strict_mode = ON
innodb_large_prefix = ON
innodb_file_format = Barracuda
```

Start or restart MySQL:
```
$ brew services start mysql56
```

You may need to reinstall the mysql2 gem if you changed your MySQL version:

    gem uninstall mysql2
    bundle install

Create and setup your development and test databases. The database.yml file assumes you have a local database server up and running (MySQL 5.6.x), accessible from user 'root' with no password.

    $ rake db:setup
    $ rake db:test:prepare

### Troubleshooting your database setup

Problems may arise if you have multiple versions of MySQL installed, or if you have installed MySQL via the OSX installer instead of or in addition to Homebrew. Below are some troubleshooting steps:

Verify that you are running the Homebrew-installed version of MySQL (as indicated by the `/usr/local/opt/mysql@5.6` directory):
```
$ ps -ef | grep mysql
  502 26965     1   0 12:23PM ??         0:00.04 /bin/sh /usr/local/opt/mysql@5.6/bin/mysqld_safe --bind-address=127.0.0.1 --datadir=/usr/local/var/mysql
```

Verify that Rails is using the Homebrew version:
```
$ rails db
```

The output should include:
```
Server version: 5.6.<x> Homebrew
```

It may also help to specify the Homebrew directories when reinstalling the `mysql2` gem:
```
$ gem uninstall mysql2
$ gem install mysql2 -v '0.3.11' --   --with-mysql-lib=$(brew --prefix mysql56)/lib   --with-mysql-dir=$(brew --prefix mysql56)   --with-mysql-config=$(brew --prefix mysql56)/bin/mysql_config   --with-mysql-include=$(brew --prefix mysql56)/include
```
    
## Elasticsearch

We're using [Elastic](http://www.elasticsearch.org/) 6.8 for fulltext search and query analytics.

    $ brew search elasticsearch
    $ brew install elasticsearch@6.8
    $ brew services start elasticsearch@6.8

To check settings and directory locations:

    $ curl "localhost:9200/_nodes/settings?pretty=true"

To change the defaults, like number of shards/replicas, edit this file:

    $ sudo vi /usr/local/Cellar/elasticsearch/6.8.8/libexec/config/elasticsearch.yml

    index.number_of_shards: 1
    index.number_of_replicas: 0

The default JVM heap is 256m with a max of 1g. You can increase it by editing your `~/Library/LaunchAgents/homebrew.mxcl.elasticsearch.plist` file like this:

    <dict>
      <key>ES_JAVA_OPTS</key>
      <string>-Xss200000</string>
      <key>ES_HEAP_SIZE</key>
      <string>4g</string>
      <key>ES_MAX_MEM</key>
      <string>4g</string>
    </dict>

Now restart it:

    $ launchctl unload ~/Library/LaunchAgents/homebrew.mxcl.elasticsearch17.plist
    $ launchctl load ~/Library/LaunchAgents/homebrew.mxcl.elasticsearch17.plist

If you aren't using Homebrew to install and configure Elasticsearch, follow the [instructions](http://www.elasticsearch.org/download/) to download and run it.

## Redis

We're using the Redis key-value store for caching, queue workflow via Resque, and some analytics. Download and install the Redis server:

<http://redis.io/download>
<http://redis.io/topics/quickstart>

Verify that redis-server is in your path

    $ which redis-server
    /opt/redis/bin/redis-server

## Imagemagick

We use Imagemagick to identify some image properties. It can also be installed with Homebrew on a Mac.

    $ brew install imagemagick

# Tests

We use poltergeist gem to test Javascript. This gem depends on PhantomJS.

Download and install PhantomJS:

<http://phantomjs.org/download.html>

It can also be installed with Homebrew on a Mac.

    $ brew tap homebrew/cask

    $ brew cask install phantomjs

If you see ```Error: The `brew link` step did not complete successfully``` when installing phantomjs, 

you may need to overwrite the symbolic link.
    
    $ brew link --overwrite phantomjs198

## Asynchronous tasks
Several long-running tasks have been moved to the background for processing via Resque. Here is how to see this in
action on your local machine, assuming you have installed the Redis server.

1. Run the redis-server

    % redis-server

1. Launch the Sinatra app to see the queues and jobs

    % resque-web ./lib/setup_resque.rb

1. In your admin center, create a SAYT suggestion "delete me". Now create a SAYT filter on the word "delete":

    <http://localhost:3000/admin/>

1. Look in the Resque web queue to see the job enqueued.

1. Start a Resque worker to run the job:

    % QUEUE=* rake environment resque:work

At this point, you should see the queue empty in Resque web, and the suggestion "delete me" should be gone from the sayt_suggestions table.
