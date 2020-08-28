Let's get you started with Lopez. First, be sure that you have `lopez` installed in your system by following the [one easy step installation](https://github.com/tokahuke/lopez#installing-the-damn-thing). To test if your installation was successful, type this in your command line:
```
lopez -V
```
which should print the Lopez version you installed, which will be the latest release.

## Setting up Postgres

Currently, Lopez supports only storing crawl data in a PostgreSQL database. So, if you have not done that already, [go get yourself a postgres](https://www.postgresql.org/download/) or use a managed cloud service like Amanzon RDS (if you have money for that sort of thing).

Now that you have got hold of a PostgreSQL cluster, it is time to create a _user_ for Lopez. Well, I mean, you can use your own credentials, if you want; any user will do, actually. Just be sure that it is an user with the `CREATEDB` privilege, i.e., a user that can create new databases in the cluster. If you want to create a user for lopez, you can execute the following commands in any database:
```pgsql
CREATE USER lopez WITH CREATEDB, PASSWORD '**your passwd here**';
```

## Creating a crawl configuration

Now, let's find something to crawl... let's see... ah! What about the `lopez` repository here in GitHub? There are not that many pages and it can prove useful. In a suitable folder create the following file and give it the name `main.lcd`:
```
// Tell lopez to stay within the repository
allow "^https://github\.com/tokahuke/lopez/"; // this is a regular expression

// But don't let it browse every tiny commit in history:
disallow "/([a-f0-9]{40})"; // commit hashes in the URL

// set a quota of 500 pages only (you can try with more later...)
set quota = 500;

// Now, let's make some "very interesting analysis":

// In the wiki pages, get the h1 headers:
select in "lopez/wiki" h1 {
   wiki-title: first(text);
}

// In the Issues section, get the issue title:
select in "lopez/issues" h1 .js-issue-title {
   issue-title: first(text);
}

// ... and don't forget the status.
select in "lopez/issues" span.State {
   issue-status: first(attr "title" capture "Status: (.*)" get "1");
}
```

## Running the crawl

Now, it is finally time to call Lopez into action. We need to tell Lopez three things:
1. Which file to use as configuration file. That is `main.lcd` in our case.
2. The _name_ of the crawl. This is a short, descriptive and unique name identifying the crawl, which will be used for
   * retrieving information from the database. Remember that the same database can store multiple crawl waves.
   * resuming you crawl if you decide to stop early.
3. The keys to the server: where is it? what is the name of the database? user name? password?

Ooops! Dinner time.

## Retrieving some actual information

## Now, it's your turn!
