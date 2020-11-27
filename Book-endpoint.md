# Book

Working with ***Book*** objects.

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

## Endpoints:
* [/api/books](https://github.com/WIERZMA1/Books-API/wiki/Book-endpoint#apibooks)
* [/api/book/{isbn}](https://github.com/WIERZMA1/Books-API/wiki/Book-endpoint#apibookisbn)
* [/api/book/search](https://github.com/WIERZMA1/Books-API/wiki/Book-endpoint#apibooksearch)
* [/api/category/{categoryName}/books](https://github.com/WIERZMA1/Books-API/wiki/Book-endpoint#apicategorycategorynamebooks)
<br>

### /api/books

**GET:**
Return list of all ***Book*** objects.

**POST:**
Creates ***Book*** object.

***

### /api/book/{isbn}

**GET:**
Return ***Book*** object with matched _isbn/id_.

**PUT:**
Update ***Book*** object with matched _isbn/id_.

**DELETE:**
Remove ***Book*** object with matched _isbn/id_.

***

### /api/book/search

**GET:**
Return all ***Book*** objects which contain certain _string_ in title/subtitle.

***

### /api/category/{categoryName}/books

**GET:**
Return all ***Book*** objects which belong to provided _category_.

***