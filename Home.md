CUCCS Chinese Drama Club Website
======================
Built with [Bootstrap](http://getbootstrap.com) (version v4.0.0 with Bootstrap CDN) to enable the best viewing experience on mobile devices.

Website now hosted on [SRCF](Hosting with SRCF) https://cuccsdc.soc.srcf.net/

[Guide](How to add a new play to the past productions) to add a new archived play

Outline
-------
- Home - `index.html`

Display the upcoming play, a showcase of some past productions and link to contacts.

- Upcoming - `upcoming.html`

Information about the upcoming play. Plots, interviews etc. After the play ends and before the next play, change the reference to this page as 'Recent play'. See [here](Upcoming-OR-Recent-Play-page).

- Past plays - `archives.html`

Archive of past plays. Plots, photos and video links. etc.

Each play is in the form of a standalone page named `<Year>_<Month>.html`. This plug-in style minimises page dependence.

- Ticketing - `ticketing.html`

Show the link to the ticketing system and T&C.

- About us - `about.html`

History of the club, contacts.

- Join us - `joinus.html`

Introduction of positions and the recruitment cycle. 

- Detailed recruitment info - `recruiting.html`.

Linked from `joinus.html`. Shows detailed info about positions.

Most of the CSS styles can be found in `/css/main.css`.