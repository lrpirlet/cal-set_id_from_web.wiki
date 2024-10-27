# Welcome to the cal-set_id_from_web wiki

## This project is a plugin for calibre

Calibre use id to identify uniquely the book. Based on the url address, the id contains all the information needed to reconstruct the url address. Each and every metadata plugin should provide Two functions:

- to encode the ID from the url ( id_from_url(self, url))
- to convert the id into an url ( get_book_url(self, identifiers) )

Calibre does chain all get_book_url() so providing an url about a book will end-up in the corresponding id.

When gathering the metadata, if the id is known beforehand, the search will be bypassed and will jump immediately to the URL of the book metadata.

The goal of my project is to reduce the load on the search engines by using an interactive approach to set the id's. Incidentally, this will provide revenue for the site.

## The base of this project

This is an extension of [noosfere_util](https://github.com/lrpirlet/cal-noosfere-util) that was limited to noosfere.com only.

## Milestone

The plugin is now able to create several id's for one book. The detached webengine has a basic bookmark, remembers cookies, and is able to pass several id's to the plugin.

At exit of webengine, the calibre db will be updated for the selected books. One 'just' needs to trigger the gathering of the metadata.

The webengine has a permanent basic bookmark, it remembers cookies.

Some field will be wiped out in the anticipation that it will be restaured according to the chosen url rather than being populated by merged information from various site about to be correct (example: series field is sometime an easy way to connect different books with the same hero when the authors do not see a series)

## To do

- documentation:
    well, let's say "ongoing"
- make the wiped out fields such as series optional:
    still to be implemented
- internationalization:
    seems ok, all text in englisg, french translation provided
- push the noosfere unscramble_publisher function to a series of worker in the background:
    still to be implemented, seems a lot less easy than I thought
- use this as a base to create entries in the calibre database about books i would like to get (such as other volume in a series):
    done, working
- auto magically chain this plugin to metadata gathering?:
    done, working
- set up the cookies for later to get a successful robotic access to the book:
    new goal, needs getting info from webengine and move it somewhere for mecanize to use it... possible???

## Warning

I have not enough skills to work fast, I have not enough time... ;-) so this wil take time to finalize, if ever.
