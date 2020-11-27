# Book

Working with Book objects.

**Endpoints**:
* /api/books
* /api/book/{isbn}
* /api/book/search

## /api/books

**GET:**
Return list of all Book objects.

## /api/book/{isbn}

**GET:**
Return Book object with matched isbn/id.

**PUT:**
Update Book object with matched isbn/id.

**DELETE:**
Remove Book object with matched isbn/id.

## /api/book/search

**GET:**
Return all Book objects which contain certain string in title/subtitle.