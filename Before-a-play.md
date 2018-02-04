# What to do before a play

## Archive the old play
- There should already be a folder under /images named as `<Year>_<Month>`.
- Duplicate the page of the old play

``upcoming.html'' should contain information about the old play. Duplicate it as `<Year>_<Month>`.html. Change the header of the new page (see other old play pages). Add photos/theme songs etc. to the page.

- Update ``archives.html``

Find the ``card-deck`` part. Copy and paste in the front of the first deck another `<div class="card mt-2 mb-2">...</div>` component. Change the image, links and text. Move other cards one slot down to keep 2 cards per row.

- Update ``index.html``

Find the 'Past Productions' part. Copy and paste in front another `<div class="card mt-2 mb-2">...</div>` component in the `<div class="card-deck">...<div>`. Change the image, links and text. Delete the oldest one as showing 2 plays is optimal.

## Put up the new play
- Create a folder under /images named as `<Year>_<Month>` and put all the photos of the play into the folder.

- ``upcoming.html`` should contain information of the previous play. Update all text, images and links in place. Change its name to "即将上演 Upcoming".

- Update nav-bar in all pages (from "最近作品 Recent play" to "即将上演 Upcoming").

- Update ``mainJumbotron`` in ``index.html`` with new images, text and link.

- Update ``#mainJumbotron.background`` in ``/CSS/CUCCSDC/css`` with the new image link.

## Ticketing information
- In ``ticketing.html``

  - Uncomment everything

  - Update introduction of the play

  - Update links in ``<option>`` in ``<select>``

- In ``index.html``

  - Uncomment the banner and update the text