Note: we've recently heard reports of problem installing this on OSX Lion.  We are currently investigation.  Please let us know if you've had problems with this as well and if you were able to solve them.  Thanks.

h2. Requirements
* ruby >= 1.8.7
* RubyGems >= 1.3.7
* rails 2.3.5
* rake
* GeoIP-devel - development headers for GeoIP a C library
* redis 2.0.X (once installed simply run the redis-server executeable)
* mysql-devel
* ImageMagick

h2. Install all the necessary gems

There are a bunch of gems that we depend on to run the server. 
You should have the redis server running when you try to install the gems.
Theoretically, all you should have to do is to do
<pre>
<code>
cd allourideas.org
(sudo) rake gems:install
cd ../pairwise-api
(sudo) rake gems:install
</code>
</pre>

Some gems may require that native extensions be built.  These native extensions may require you to install additional libraries.  I've tried to enumerate them above in the requirements  (e.g., GeoIP-devel, mysql-devel, etc.).

You may first have to install the redis-store and fastercsv gems manually. Try

sudo gem install redis-store fastercsv

Then try the rake gems:install command again. If you get another error 
saying "no such file to load -- dist_redis," try

<code>sudo gem install ezmobius-redis-rb --source http://gems.github.com --version 0.1</code>

and then use the rake gems:install command again.


h2. Set up the GeoLite City database

Download the file here: (click on "Download the latest GeoLite City Binary Format")

http://www.maxmind.com/app/geolitecity 

Decompress the file and put it in /allourideas2/db/

h2. Set up the mysql database

Open config/database.yml in the allourideas.org directory and edit the file, making sure
the user (perhaps root) has access. I added the lines: 

host: localhost
user: root
password: my_password

Create the database with <code>rake db:create</code> and then <code>rake db:schema:load</code>.

Repeat these steps for config/database.yml in the pairwise-api directory.

h2. Start up the servers.

To use the AOI website locally, you'll need to start both servers,
with the frontend code listening on port 3001 and the pairwise server
listening on 3000 . You can do that by doing:

<pre>
<code>
cd allourideas.org
./script/server -p 3001
</code>
</pre>

#In a separate terminal
<pre>
<code>
cd pairwise-api
./script/server -p 3000
</code>
</pre>

If the server fails to start, check that all of the gem dependencies
have been satisfied.

At this point, you should be able to see a rendered version of the
front page by visiting http://localhost:3001. If you try to create a
question, it will probably error out.

h2. Create an authorized 'allourideas' user on the pairwise site.

Since the pairwise api server authenticates each request we make to
it, we'll need to create an allourideas user on the pairwise site. 
<pre>
<code>
cd pairwise-api
./script/console #launches the rails console
u = User.create!(:email => 'pairwisetest@dkapadia.com', :password => 'wheatthins', :password_confirmation => "wheatthins")
u.email_confirmed = true
u.save!
</code>
</pre>

To get photocracy working, you'll need to add another user to the pairwise site.

<pre>
<code>
cd pairwise-api
./script/console #launches the rails console
u = User.create!(:email => 'photocracytest@dkapadia.com', :password => 'saltines', :password_confirmation => "saltines")
u.email_confirmed = true
u.save!
</code>
</pre>

h2. Add entry to local hosts file

To trigger photocracy, the code checks for the string "photocracy" in the URL.  What I've done is added an entry to my <code>/etc/hosts</code> file:

<code>
0.0.0.0 photocracy
</code>

This allows you to visit http://photocracy:3001/.

At this point, you should be able to navigate to
http://localhost:3001/questions/new and create your own question. Once
you've created a question, verify that voting and other site
functionality work as expected.


h1. Setting Up a Testing Environment

h2. Pairwise
* First, make sure that the database exists <code>RAILS_ENV=test rake db:create</code>
* Then copy the dev. schema to the testing database <code>rake db:test:prepare</code>
* Although the rspec gem provides an executable, under debian testing I also needed to install the librspec-ruby package <code>aptitude install librspec-ruby</code>
* Rspec will complain about a missing source file unless you have this gem <code>gem install rspec-rails</code>.
* You'll likely need to install a slew of other gems as well.  Attempting to run tests (see below) and viewing the errors will let you know which gems need installing.
* in your pairwise directory, run <code>spec spec/</code>

h2. allourideas
* Setup test database: <code>RAILS_ENV=test rake db:create; rake db:test:load; rake db:test:prepare</code>
* Install required gems: <code>RAILS_ENV=test rake gems:install</code>
* You'll need a pairwise server running on port 4000.  The test pairwise server, should have the authorized user that the tests use (see above for the command to create that).  Check PAIRWISE_USERNAME and PAIRWISE_PASSWORD in config/environments/test.rb to see which user / pass that the tests user.
* Running tests all: <code>./script/cucumber --no-profile</code>
* Running a specific feature: <code>./script/cucumber --no-profile --require features --require lib features/photocracy/crossfade_voting.feature</code>