**Karate version**

![](https://karatelabs.github.io/karate/karate-demo/src/test/resources/karate-hello-world.jpg)

**T-Rext version**

```
Feature: Cat Api
Lorem ipsum dolor sit amet

Scenario: create a cat
url https://myhost.com/v1/cats
method post
body
```
{ "name": "billie" }
```
headers
header Content-type = application/json
asserts
assertThat ${status} isEqualTo 201
assertThat $.id isNotNull
context
setVar "catId" $.id

Scenario: retrieve cat
url https://myhost.com/v1/cats/${catId}
method get
headers
header Content-type = application/json
asserts
assertThat ${status} isEqualTo 200
```