Welcome to the bookshelf wiki!

## Questions and Notes

**.ENV**
After creating database DATABASE_URL is in .ENV and defaults to name of app (so what about _dev or _prod when I push to Heroku). Starting out with the following:
```
HANAMI_PORT=2300
HANAMI_ENV=development
DATABASE_URL=postgres://localhost/bookshelf_dev
```
+ When trying to run rspec or db create received error `Hanami::ComponentLoadError: A database_url for gateway default is required to start :db.`
+ Moved DATABASE_URL back in .ENV and it was happy again.
+ Changed port setting in `.env.local` and it seemed to read that.
