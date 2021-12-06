# TODO List

- Some of the deps in Gemfile are out of date
- Gemfile.lock could be updated for a newer version of bundler
- [In progress](https://github.com/igrigorik/gharchive.org/pull/264) Is the Procfile needed? It seems to be a Heroku artifact that probably isn't needed anymore
- [In progress](https://github.com/igrigorik/gharchive.org/pull/262) tasks.cron is slightly out of sync with production and could be moved to a separate directory.
- Handle email obfuscation in similar fashion to production (there are differences)
- Check token handling

# Procfile

The Procfile is used to export to Debian's upstart: http://blog.daviddollar.org/2011/05/06/introducing-foreman.html