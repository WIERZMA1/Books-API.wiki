* [Book](https://github.com/WIERZMA1/Books-API/wiki/REST-endpoints#book)
* [Author](https://github.com/WIERZMA1/Books-API/wiki/REST-endpoints#author)
* [Category](https://github.com/WIERZMA1/Books-API/wiki/REST-endpoints#category)

# Book

Working with ***Book*** endpoints.

## Book object model:
| Name | Type | Required | Examples |
| ---- | ---- | -------- | -------- |
| isbn | string | true | <code>isbn = 9780974435589</code> |
| title | string | false | <code>title = Conducting the Java Job Interview</code> |
| subtitle | string |false | <code>subtitle = IT Manager Guide for Java with Interview Questions</code> |
| publisher | string |false | <code>publisher = Rampant TechPress</code> |
| publishedDate | long |false | <code>publishedDate = 0</code> |
| description | string |false | <code>description = Offering accumulated observations (... truncated for better clarity)</code> |
| pageCount | integer |false | <code>pageCount = 150</code> |
| thumbnailUrl | string |false | <code>thumbnailUrl = http://books.google.com/books/content?id=JIpRKUQSJnIC&printsec=frontcover&img=1&zoom=1&edge=curl&source=gbs_api</code> |
| language | string |false | <code>language = en</code> |
| previewLink | string |false | <code>previewLink = http://books.google.pl/books?id=JIpRKUQSJnIC&printsec=frontcover&dq=java&hl=&cd=15&source=gbs_api</code> |
| rating | double |false | <code>rating = 4.0 </code> |
| authors | array |false | <code>authors = [Cay S. Horstmann,Gary Cornell]</code> |
| categories | array |false | <code>categories = [java,computers]</code> |

## Endpoints:
* [/api/books](https://github.com/WIERZMA1/Books-API/wiki/Book-endpoint#apibooks)
* [/api/book/{isbn}](https://github.com/WIERZMA1/Books-API/wiki/Book-endpoint#apibookisbn)
* [/api/book/search](https://github.com/WIERZMA1/Books-API/wiki/Book-endpoint#apibooksearch)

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
<br>

# Author Endpoint

Working with ***Author*** endpoint.

## Author object model:
| Name | Type | Required | Examples |
| ---- | ---- | -------- | -------- |
| name | string | true | <code>name = Bert Bates</code> |
| rating | double |false | <code>rating = 4.5 </code> |
| bookIds | array |false | <code>bookIds = [9788324677610,9788324677658]</code> |

## Endpoints:
* [/api/authors](https://github.com/WIERZMA1/Books-API/wiki/Book-endpoint#apiauthors)
* [/api/author/{name}](https://github.com/WIERZMA1/Books-API/wiki/Book-endpoint#apiauthorname)
* [/api/author/search](https://github.com/WIERZMA1/Books-API/wiki/Book-endpoint#apiauthorsearch)
* [/api/author/{authorName}/books](https://github.com/WIERZMA1/Books-API/wiki/Book-endpoint#apiauthorauthornamebooks)

### /api/authors

**GET:**
Return list of all ***Author*** objects.

***

### /api/author/{name}

**GET:**
Return ***Author*** object with matched _name_.

***

### /api/author/search

**GET:**
Return all ***Author*** objects which contain certain _string_ in name/surname.

***

### /api/author/{authorName}/books

**GET:**
Return all ***Book*** objects which has been written by provided _author_.

***
<br>

# Category Endpoint

Working with ***Category*** endpoint.

## Category object model:
| Name | Type | Required | Examples |
| ---- | ---- | -------- | -------- |
| name | string | true | <code>name = programming</code> |
| bookIds | array |false | <code>bookIds = [9788324677610,9788324677658]</code> |

## Endpoints:
* [/api/categories](https://github.com/WIERZMA1/Books-API/wiki/Book-endpoint#apicategories)
* [/api/category/{categoryName}/books](https://github.com/WIERZMA1/Books-API/wiki/Book-endpoint#apicategorycategorynamebooks)

### /api/categories

**GET:**
Return list of all ***Categories*** objects.

***

### /api/category/{categoryName}/books

**GET:**
Return all ***Book*** objects which belong to provided _category_.

***