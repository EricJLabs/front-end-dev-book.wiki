google search

    var thumbnails = document.querySelectorAll('[data-deferred="1"]');
    var thumbnailArray = [].slice.call(thumbnails);
    thumbnailArray.forEach(function (thumb) {
        thumb.addEventListener('click', function (event) {
            event.preventDefault();
        });
    });

Didn't work for image search.  I tried the query '[data-sz="f"]'...no dice but it is showing a popup of sorts not a page change.

