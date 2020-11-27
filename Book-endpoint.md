# Book

Working with ***Book*** objects.

## Book object model:
| Name | Type | Required | Examples |
| ---- | ---- | -------- | -------- |
| isbn | string | true | <div class="text-inherit">"isbn":"9780974435589"</div> |
| title | string | false | "title":"Conducting the Java Job Interview" |
| subtitle | string |false | "subtitle":"IT Manager Guide for Java with Interview Questions" |
| publisher | string |false | "publisher":"Rampant TechPress" |
| publishedDate | long |false | "publishedDate":0 |
| description | string |false | "description":"Offering accumulated observations (...)." |
| pageCount | integer |false | "pageCount":150 |
| thumbnailUrl | string |false | "thumbnailUrl":"" |
| language | string |false | "language":"en" |
| previewLink | string |false | "previewLink":"http://books.google.pl/books?id=JIpRKUQSJnIC&printsec=frontcover&dq=java&hl=&cd=15&source=gbs_api" |
| rating | double |false | "rating":4.0 |
| authors | list |false | "authors":["Cay S. Horstmann","Gary Cornell" |
| categories | list |false | "categories":["java","computers"] |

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