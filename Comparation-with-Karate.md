**Karate version**

![](https://karatelabs.github.io/karate/karate-demo/src/test/resources/karate-hello-world.jpg)

![image](https://user-images.githubusercontent.com/3322836/236533517-440f4465-80c5-4241-9c6b-d5e0eb4f621c.png)


**T-Rext version**

<pre>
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
</pre>