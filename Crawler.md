# TODO List

- Some of the deps in Gemfile are out of date
- Gemfile.lock could be updated for a newer version of bundler

# Startup

The Procfile is used to export Debian's [upstart](https://upstart.ubuntu.com/) using [foreman](http://blog.daviddollar.org/2011/05/06/introducing-foreman.html).

At the moment, this seems to be relying on `/etc/github-crawler-1.conf` for defining the service, but running it on VM creation seems to be a manual task since it doesn't show up in the list of services when you run `sudo service --status-all`, but I may be misunderstanding upstart.