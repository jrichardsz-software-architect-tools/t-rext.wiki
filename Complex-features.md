In these examples you could see 

- several get and post invocations
- multi line body
- variables usage
- variables propagation

<pre>
Feature:   Some feature name
Some description like ed ut perspiciatis unde omnis iste natus error sit voluptatem

Scenario: some scenario name
url ${apiBaseUrl}
method get
headers
header Authorization = Bearer 12345789
header Content-type = application/json
asserts
assertThat ${status} isEqualTo 200
assertThat $.status isEqualTo 200
assertThat $.content.length() isGreaterThanOrEqualTo 0
context
setVar "initialQuantityBook" $.content.length()




Scenario: /v1/book create
url ${apiBaseUrl}
method post
headers
header Authorization = Bearer 12345789
header Content-type = application/json
body
```
{
	"author": "${bookAuthor}",
	"title": "${bookTitle}",
	"isbn": "${bookIsbn}"
}
```
asserts
assertThat ${status} isEqualTo 200
assertThat $.status isEqualTo 200




Scenario: /v1/book findAll after create
url ${apiBaseUrl}
method get
headers
header Authorization = Bearer 12345789
header Content-type = application/json
asserts
assertThat ${status} isEqualTo 200
assertThat $.status isEqualTo 200
assertThat $.content.length() isGreaterThan ${initialQuantityBook}




Scenario: /v1/book query 
url ${apiBaseUrl}/query
method post
headers
header Authorization = Bearer 12345789
header Content-type = application/json
body
```
{
	"id":"findByTitle",
	"parameters":{
		"title":"${bookTitle}"        
	}
}
```
asserts
assertThat ${status} isEqualTo 200
assertThat $.status isEqualTo 200
assertThat $.content.length() isEqualTo 1
assertThat $.content[0].author isEqualTo ${bookAuthor}
context
setVar "bookId" $.content[0].id




Scenario: /v1/book update
url ${apiBaseUrl}
method put
headers
header Authorization = Bearer 12345789
header Content-type = application/json
body
```
{
	"id": ${bookId},
	"author": "${bookAuthor}-updated",
	"title": "${bookTitle}-updated"
}
```
asserts
assertThat ${status} isEqualTo 200
assertThat $.status isEqualTo 200




Scenario: /v1/book findById
url ${apiBaseUrl}/${bookId}
method get
headers
header Authorization = Bearer 12345789
header Content-type = application/json
asserts
assertThat ${status} isEqualTo 200
assertThat $.status isEqualTo 200
assertThat $.content.author startsWith ${bookAuthor}
assertThat $.content.title startsWith ${bookTitle}




Scenario: /v1/book operation validate-isbn 
url ${apiBaseUrl}/validate-isbn
method post
headers
header Authorization = Bearer 12345789
header Content-type = application/json
body
```
{
	"isbn":"ISBN-123456789"
}
```
asserts
assertThat ${status} isEqualTo 200
assertThat $.status isEqualTo 200
assertThat $.content.isValid isEqualTo true




Scenario: /v1/book deleteById
url ${apiBaseUrl}/${bookId}
method delete
headers
header Authorization = Bearer 12345789
header Content-type = application/json
asserts
assertThat ${status} isEqualTo 200
assertThat $.status isEqualTo 200




Scenario: /v1/book findById delete validation
url ${apiBaseUrl}/${bookId}
method get
headers
header Authorization = Bearer 12345789
header Content-type = application/json
asserts
assertThat ${status} isEqualTo 200
assertThat $.status isEqualTo 200404




Scenario: /v1/book/shutdown-pirate-providers engine to engine
url ${apiBaseUrl}/shutdown-pirate-providers
method post
headers
header Authorization = Bearer 12345789
header Content-type = application/json
body
```
{
	"ip":"10.10.10.50"
}
```
asserts
assertThat ${status} isEqualTo 200
assertThat $.status isEqualTo 200
assertThat $.content.shutdownMessage isEqualTo "All pirate servers were deleted"

</pre>
