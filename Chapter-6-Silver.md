Google search

After rereading the problem and they want all links not just images it needs to select all the 'a' elements.

    var anchors = document.getElementsByTagName('a');
    var anchorArray = [].slice.call(anchors);
    anchorArray.forEach(function (anchor) {
        anchor.addEventListener('click', function (event) {
        event.preventDefault();
      });
    });

Below is my original attempt to disable click on images on the page

~~Google search~~

    var thumbnails = document.querySelectorAll('[data-deferred="1"]');
    var thumbnailArray = [].slice.call(thumbnails);
    thumbnailArray.forEach(function (thumb) {
        thumb.addEventListener('click', function (event) {
            event.preventDefault();
        });
    });

~~Didn't work for image search.  I tried the query '[data-sz="f"]'...no dice but it is showing a popup of sorts not a page change.~~

