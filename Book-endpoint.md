# Book

Working with ***Book*** objects.

## Endpoints:
* /api/books
* /api/book/{isbn}
* /api/book/search
* /api/category/{categoryName}/books

## Book object model:
| Name | Type | Required | Examples |
| ---- | ---- | -------- | -------- |
| isbn | string | true |  |
| title | string | false |  |
| subtitle | string |false |  |
| publisher | string |false |  |
| publishedDate | long |false |  |
| description | string |false |  |
| pageCount | integer |false |  |
| thumbnailUrl | string |false |  |
| language | string |false |  |
| previewLink | string |false |  |
| rating | double |false |  |
| authors | list |false |  |
| categories | list |false |  |

### /api/books

**GET:**
Return list of all ***Book*** objects.

### /api/book/{isbn}

**GET:**
Return ***Book*** object with matched _isbn/id_.

**PUT:**
Update ***Book*** object with matched _isbn/id_.

**DELETE:**
Remove ***Book*** object with matched _isbn/id_.

### /api/book/search

**GET:**
Return all ***Book*** objects which contain certain _string_ in title/subtitle.

### /api/category/{categoryName}/books

**GET:**
Return all ***Book*** objects which belong to provided _category_.