h2. Set up the mysql database

Open <code>config/database.yml</code> and edit the test block in the file, adding the appropriate host, username, and password for accessing the MySQL server. The development block should look something like this: 

<pre><code>test: &test
  <<: *default
  database: pairwise_test
  host: localhost
  username: root
  password: my_password
</pre></code>

* Make sure that the database exists <code>RAILS_ENV=test ./bin/rake db:create</code>
* Make sure the schema is loaded <code>RAILS_ENV=test ./bin/rake db:schema:load</code>
* Copy the dev. schema to the testing database <code>./bin/rake db:test:prepare</code>
* Make sure you have redis-server running as noted in the Requirements section
* To run the tests, in your pairwise directory, run <code>./bin/spec spec/</code>