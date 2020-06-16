EVO Request context is the upgraded version of [fiber.Context](https://github.com/gofiber/docs/blob/master/ctx.md) with extra features.

---
description: >-
  The Request struct represents the Context which hold the HTTP request and
  response. It has methods for the request query string, parameters, body, HTTP
  headers and so on.
---

# Request

## Accepts

Checks, if the specified **extensions** or **content** **types** are acceptable.

{% hint style="info" %}
Based on the request’s [Accept](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Accept) HTTP header.
{% endhint %}

{% code title="Signature" %}
```go
request.Accepts(types ...string)                 string
request.AcceptsCharsets(charsets ...string)      string
request.AcceptsEncodings(encodings ...string)    string
request.AcceptsLanguages(langs ...string)        string
```
{% endcode %}

{% code title="Example" %}
```go
// Accept: text/*, application/json

app.Get("/", func(c *fiber.Ctx) {
  request.Accepts("html")             // "html"
  request.Accepts("text/html")        // "text/html"
  request.Accepts("json", "text")     // "json"
  request.Accepts("application/json") // "application/json"
  request.Accepts("image/png")        // ""
  request.Accepts("png")              // ""
})
```
{% endcode %}

Fiber provides similar functions for the other accept headers.

```go
// Accept-Charset: utf-8, iso-8859-1;q=0.2
// Accept-Encoding: gzip, compress;q=0.2
// Accept-Language: en;q=0.8, nl, ru

app.Get("/", func(c *fiber.Ctx) {
  request.AcceptsCharsets("utf-16", "iso-8859-1") 
  // "iso-8859-1"

  request.AcceptsEncodings("compress", "br") 
  // "compress"

  request.AcceptsLanguages("pt", "nl", "ru") 
  // "nl"
})
```

## Append

Appends the specified **value** to the HTTP response header field.

{% hint style="warning" %}
If the header is **not** already set, it creates the header with the specified value.
{% endhint %}

{% code title="Signature" %}
```go
request.Append(field, values ...string)
```
{% endcode %}

{% code title="Example" %}
```go
app.Get("/", func(c *fiber.Ctx) {
  request.Append("Link", "http://google.com", "http://localhost")
  // => Link: http://localhost, http://google.com

  request.Append("Link", "Test")
  // => Link: http://localhost, http://google.com, Test
})
```
{% endcode %}

## Attachment

Sets the HTTP response [Content-Disposition](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Disposition) header field to `attachment`.

{% code title="Signature" %}
```go
request.Attachment(file ...string)
```
{% endcode %}

{% code title="Example" %}
```go
app.Get("/", func(c *fiber.Ctx) {
  request.Attachment()
  // => Content-Disposition: attachment

  request.Attachment("./upload/images/logo.png")
  // => Content-Disposition: attachment; filename="logo.png"
  // => Content-Type: image/png
})
```
{% endcode %}

## App

Returns the [\*App](app.md#new) reference so you could easily access all application settings.

{% code title="Signature" %}
```go
request.App() *App
```
{% endcode %}

{% code title="Example" %}
```go
app.Get("/bodylimit", func(c *fiber.Ctx) {
  bodylimit := request.App().Settings.BodyLimit
  request.Send(bodylimit)
})
```
{% endcode %}

## BaseURL

Returns base URL \(**protocol** + **host**\) as a `string`.

{% code title="Signature" %}
```go
request.BaseURL() string
```
{% endcode %}

{% code title="Example" %}
```go
// GET https://example.com/page#chapter-1

app.Get("/", func(c *fiber.Ctx) {
  request.BaseURL() // https://example.com
})
```
{% endcode %}

## Body

Contains the **raw body** submitted in a **POST** request.

{% code title="Signature" %}
```go
request.Body() string
```
{% endcode %}

{% code title="Example" %}
```go
// curl -X POST http://localhost:8080 -d user=john

app.Post("/", func(c *fiber.Ctx) {
  // Get raw body from POST request:
  request.Body() // user=john
})
```
{% endcode %}

> _Returned value is only valid within the handler. Do not store any references.  
> Make copies or use the_ [_**`Immutable`**_](app.md#settings) _setting instead._ [_Read more..._](./#zero-allocation)

## BodyParser

Binds the request body to a struct. `BodyParser` supports decoding query parameters and the following content types based on the `Content-Type` header:

* `application/json`
* `application/xml`
* `application/x-www-form-urlencoded`
* `multipart/form-data`

{% code title="Signature" %}
```go
request.BodyParser(out interface{}) error
```
{% endcode %}

{% code title="Example" %}
```go
// Field names should start with an uppercase letter
type Person struct {
    Name string `json:"name" xml:"name" form:"name" query:"name"`
    Pass string `json:"pass" xml:"pass" form:"pass" query:"pass"`
}

app.Post("/", func(c *fiber.Ctx) {
        p := new(Person)

        if err := request.BodyParser(p); err != nil {
            log.Fatal(err)
        }

        log.Println(p.Name) // john
        log.Println(p.Pass) // doe
})
// Run tests with the following curl commands

// curl -X POST -H "Content-Type: application/json" --data "{\"name\":\"john\",\"pass\":\"doe\"}" localhost:3000

// curl -X POST -H "Content-Type: application/xml" --data "<login><name>john</name><pass>doe</pass></login>" localhost:3000

// curl -X POST -H "Content-Type: application/x-www-form-urlencoded" --data "name=john&pass=doe" localhost:3000

// curl -X POST -F name=john -F pass=doe http://localhost:3000

// curl -X POST "http://localhost:3000/?name=john&pass=doe"
```
{% endcode %}

## ClearCookie

Expire a client cookie \(_or all cookies if left empty\)_

{% code title="Signature" %}
```go
request.ClearCookie(key ...string)
```
{% endcode %}

{% code title="Example" %}
```go
app.Get("/", func(c *fiber.Ctx) {
  // Clears all cookies:
  request.ClearCookie()

  // Expire specific cookie by name:
  request.ClearCookie("user")

  // Expire multiple cookies by names:
  request.ClearCookie("token", "session", "track_id", "version")
})
```
{% endcode %}

## Context

Returns context.Context that carries a deadline, a cancellation signal, and other values across API boundaries.  
  
**Signature**

```go
request.Context() context.Context
```

## Cookie

Set cookie

**Signature**

```text
request.Cookie(*Cookie)
```

```go
type Cookie struct {
    Name     string
    Value    string
    Path     string
    Domain   string
    Expires  time.Time
    Secure   bool
    HTTPOnly bool
    SameSite string // lax, strict, none
}
```

{% code title="Example" %}
```go
app.Get("/", func(c *fiber.Ctx) {
  // Create cookie
  cookie := new(fiber.Cookie)
  cookie.Name = "john"
  cookie.Value = "doe"
  cookie.Expires = time.Now().Add(24 * time.Hour)

  // Set cookie
  request.Cookie(cookie)
})
```
{% endcode %}

## Cookies

Get cookie value by key.

**Signatures**

```go
request.Cookies(key string) string
```

{% code title="Example" %}
```go
app.Get("/", func(c *fiber.Ctx) {
  // Get cookie by key:
  request.Cookies("name") // "john"
})
```
{% endcode %}

> _Returned value is only valid within the handler. Do not store any references.  
> Make copies or use the_ [_**`Immutable`**_](app.md#settings) _setting instead._ [_Read more..._](./#zero-allocation)

## Download

Transfers the file from path as an `attachment`.

Typically, browsers will prompt the user for download. By default, the [Content-Disposition](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Disposition) header `filename=` parameter is the file path \(_this typically appears in the browser dialog_\).

Override this default with the **filename** parameter.

{% code title="Signature" %}
```go
request.Download(path, filename ...string) error
```
{% endcode %}

{% code title="Example" %}
```go
app.Get("/", func(c *fiber.Ctx) {
  if err := request.Download("./files/report-12345.pdf"); err != nil {
    request.Next(err) // Pass err to fiber
  }
  // => Download report-12345.pdf

  if err := request.Download("./files/report-12345.pdf", "report.pdf"); err != nil {
    request.Next(err) // Pass err to fiber
  }
  // => Download report.pdf
})
```
{% endcode %}

## Fasthttp

You can still **access** and use all **Fasthttp** methods and properties.

**Signature**

{% hint style="info" %}
Please read the [Fasthttp Documentation](https://pkg.go.dev/github.com/valyala/fasthttp?tab=doc) for more information.
{% endhint %}

**Example**

```go
app.Get("/", func(c *fiber.Ctx) {
  request.Fasthttp.Request.Header.Method()
  // => []byte("GET")

  request.Fasthttp.Response.Write([]byte("Hello, World!"))
  // => "Hello, World!"
})
```

## Error

This contains the error information that thrown by a panic or passed via the [`Next(err)`](https://github.com/gofiber/docs/tree/8d965e1e05fb67f965934586c78335ef29f52128/context/README.md#error) method.

{% code title="Signature" %}
```go
request.Error() error
```
{% endcode %}

{% code title="Example" %}
```go
func main() {
  app := fiber.New()
  app.Post("/api/register", func (c *fiber.Ctx) {
    if err := request.JSON(&User); err != nil {
      request.Next(err)
    }
  })
  app.Get("/api/user", func (c *fiber.Ctx) {
    if err := request.JSON(&User); err != nil {
      request.Next(err)
    }
  })
  app.Put("/api/update", func (c *fiber.Ctx) {
    if err := request.JSON(&User); err != nil {
      request.Next(err)
    }
  })
  app.Use("/api", func(c *fiber.Ctx) {
    request.Set("Content-Type", "application/json")
    request.Status(500).Send(request.Error())
  })
  app.Listen(1337)
}
```
{% endcode %}

## Format

Performs content-negotiation on the [Accept](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Accept) HTTP header. It uses [Accepts](ctx.md#accepts) to select a proper format.

{% hint style="info" %}
If the header is **not** specified or there is **no** proper format, **text/plain** is used.
{% endhint %}

{% code title="Signature" %}
```go
request.Format(body interface{})
```
{% endcode %}

{% code title="Example" %}
```go
app.Get("/", func(c *fiber.Ctx) {
  // Accept: text/plain
  request.Format("Hello, World!")
  // => Hello, World!

  // Accept: text/html
  request.Format("Hello, World!")
  // => <p>Hello, World!</p>

  // Accept: application/json
  request.Format("Hello, World!")
  // => "Hello, World!"
})
```
{% endcode %}

## FormFile

MultipartForm files can be retrieved by name, the **first** file from the given key is returned.

{% code title="Signature" %}
```go
request.FormFile(name string) (*multipart.FileHeader, error)
```
{% endcode %}

{% code title="Example" %}
```go
app.Post("/", func(c *fiber.Ctx) {
  // Get first file from form field "document":
  file, err := request.FormFile("document")

  // Check for errors:
  if err == nil {
    // Save file to root directory:
    request.SaveFile(file, fmt.Sprintf("./%s", file.Filename))
  }
})
```
{% endcode %}

## FormValue

Any form values can be retrieved by name, the **first** value from the given key is returned.

{% code title="Signature" %}
```go
request.FormValue(name string) string
```
{% endcode %}

{% code title="Example" %}
```go
app.Post("/", func(c *fiber.Ctx) {
  // Get first value from form field "name":
  request.FormValue("name")
  // => "john" or "" if not exist
})
```
{% endcode %}

> _Returned value is only valid within the handler. Do not store any references.  
> Make copies or use the_ [_**`Immutable`**_](app.md#settings) _setting instead._ [_Read more..._](./#zero-allocation)

## Fresh

[https://expressjs.com/en/4x/api.html\#req.fresh](https://expressjs.com/en/4x/api.html#req.fresh)

{% hint style="info" %}
Not implemented yet, pull requests are welcome!
{% endhint %}

## Get

Returns the HTTP request header specified by field.

{% hint style="success" %}
The match is **case-insensitive**.
{% endhint %}

{% code title="Signature" %}
```go
request.Get(field string) string
```
{% endcode %}

{% code title="Example" %}
```go
app.Get("/", func(c *fiber.Ctx) {
  request.Get("Content-Type") // "text/plain"
  request.Get("CoNtEnT-TypE") // "text/plain"
  request.Get("something")    // ""
})
```
{% endcode %}

> _Returned value is only valid within the handler. Do not store any references.  
> Make copies or use the_ [_**`Immutable`**_](app.md#settings) _setting instead._ [_Read more..._](./#zero-allocation)

## Hostname

Contains the hostname derived from the [Host](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Host) HTTP header.

{% code title="Signature" %}
```go
request.Hostname() string
```
{% endcode %}

{% code title="Example" %}
```go
// GET http://google.com/search

app.Get("/", func(c *fiber.Ctx) {
  request.Hostname() // "google.com"
})
```
{% endcode %}

> _Returned value is only valid within the handler. Do not store any references.  
> Make copies or use the_ [_**`Immutable`**_](app.md#settings) _setting instead._ [_Read more..._](./#zero-allocation)

## IP

Returns the remote IP address of the request.

{% code title="Signature" %}
```go
request.IP() string
```
{% endcode %}

{% code title="Example" %}
```go
app.Get("/", func(c *fiber.Ctx) {
  request.IP() // "127.0.0.1"
})
```
{% endcode %}

## IPs

Returns an array of IP addresses specified in the [X-Forwarded-For](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/X-Forwarded-For) request header.

{% code title="Signature" %}
```go
request.IPs() []string
```
{% endcode %}

{% code title="Example" %}
```go
// X-Forwarded-For: proxy1, 127.0.0.1, proxy3

app.Get("/", func(c *fiber.Ctx) {
  request.IPs() // ["proxy1", "127.0.0.1", "proxy3"]
})
```
{% endcode %}

## Is

Returns the matching **content type**, if the incoming request’s [Content-Type](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Type) HTTP header field matches the [MIME type](https://developer.mozilla.org/ru/docs/Web/HTTP/Basics_of_HTTP/MIME_types) specified by the type parameter.

{% hint style="info" %}
If the request has **no** body, it returns **false**.
{% endhint %}

{% code title="Signature" %}
```go
request.Is(t string) bool
```
{% endcode %}

{% code title="Example" %}
```go
// Content-Type: text/html; charset=utf-8

app.Get("/", func(c *fiber.Ctx) {
  request.Is("html")  // true
  request.Is(".html") // true
  request.Is("json")  // false
})
```
{% endcode %}

## JSON

Converts any **interface** or **string** to JSON using [Jsoniter](https://github.com/json-iterator/go).

{% hint style="info" %}
JSON also sets the content header to **application/json**.
{% endhint %}

{% code title="Signature" %}
```go
request.JSON(v interface{}) error
```
{% endcode %}

{% code title="Example" %}
```go
type SomeStruct struct {
  Name string
  Age  uint8
}

app.Get("/json", func(c *fiber.Ctx) {
  // Create data struct:
  data := SomeStruct{
    Name: "Grame",
    Age:  20,
  }

  if err := request.JSON(data); err != nil {
    request.Status(500).Send(err)
    return
  }
  // => Content-Type: application/json
  // => "{"Name": "Grame", "Age": 20}"

  if err := request.JSON(fiber.Map{
    "name": "Grame",
    "age": 20,
  }); err != nil {
    request.Status(500).Send(err)
    return
  }
  // => Content-Type: application/json
  // => "{"name": "Grame", "age": 20}"
})
```
{% endcode %}

## JSONP

Sends a JSON response with JSONP support. This method is identical to [JSON](ctx.md#json), except that it opts-in to JSONP callback support. By default, the callback name is simply callback.

Override this by passing a **named string** in the method.

{% code title="Signature" %}
```go
request.JSONP(v interface{}, callback ...string) error
```
{% endcode %}

{% code title="Example" %}
```go
type SomeStruct struct {
  name string
  age  uint8
}

app.Get("/", func(c *fiber.Ctx) {
  // Create data struct:
  data := SomeStruct{
    name: "Grame",
    age:  20,
  }

  request.JSONP(data)
  // => callback({"name": "Grame", "age": 20})

  request.JSONP(data, "customFunc")
  // => customFunc({"name": "Grame", "age": 20})
})
```
{% endcode %}

## Links

Joins the links followed by the property to populate the response’s [Link](https://developer.mozilla.org/ru/docs/Web/HTTP/Headers/Link) HTTP header field.

{% code title="Signature" %}
```go
request.Links(link ...string)
```
{% endcode %}

{% code title="Example" %}
```go
app.Get("/", func(c *fiber.Ctx) {
  request.Link(
    "http://api.example.com/users?page=2", "next",
    "http://api.example.com/users?page=5", "last",
  )
  // Link: <http://api.example.com/users?page=2>; rel="next",
  //       <http://api.example.com/users?page=5>; rel="last"
})
```
{% endcode %}

## Locals

Method that stores string variables scoped to the request and therefore available only to the routes that match the request.

{% hint style="success" %}
This is useful, if you want to pass some **specific** data to the next middleware.
{% endhint %}

{% code title="Signature" %}
```go
request.Locals(key string, value ...interface{}) interface{}
```
{% endcode %}

{% code title="Example" %}
```go
app.Get("/", func(c *fiber.Ctx) {
  request.Locals("user", "admin")
  request.Next()
})

app.Get("/admin", func(c *fiber.Ctx) {
  if request.Locals("user") == "admin" {
    request.Status(200).Send("Welcome, admin!")
  } else {
    request.SendStatus(403)
    // => 403 Forbidden
  }
})
```
{% endcode %}

## Location

Sets the response [Location](https://developer.mozilla.org/ru/docs/Web/HTTP/Headers/Location) HTTP header to the specified path parameter.

{% code title="Signature" %}
```go
request.Location(path string)
```
{% endcode %}

{% code title="Example" %}
```go
app.Post("/", func(c *fiber.Ctx) {
  request.Location("http://example.com")
  request.Location("/foo/bar")
})
```
{% endcode %}

## Method

Contains a string corresponding to the HTTP method of the request: `GET`, `POST`, `PUT` and so on.  
Optionally, you could override the method by passing a string.

{% code title="Signature" %}
```go
request.Method(override ...string) string
```
{% endcode %}

{% code title="Example" %}
```go
app.Post("/", func(c *fiber.Ctx) {
  request.Method() // "POST"
})
```
{% endcode %}

## MultipartForm

To access multipart form entries, you can parse the binary with `MultipartForm()`. This returns a `map[string][]string`, so given a key the value will be a string slice.

{% code title="Signature" %}
```go
request.MultipartForm() (*multipart.Form, error)
```
{% endcode %}

{% code title="Example" %}
```go
app.Post("/", func(c *fiber.Ctx) {
  // Parse the multipart form:
  if form, err := request.MultipartForm(); err == nil {
    // => *multipart.Form

    if token := form.Value["token"]; len(token) > 0 {
      // Get key value:
      fmt.Println(token[0])
    }

    // Get all files from "documents" key:
    files := form.File["documents"]
    // => []*multipart.FileHeader

    // Loop through files:
    for _, file := range files {
      fmt.Println(file.Filename, file.Size, file.Header["Content-Type"][0])
      // => "tutorial.pdf" 360641 "application/pdf"

      // Save the files to disk:
      request.SaveFile(file, fmt.Sprintf("./%s", file.Filename))
    }
  }
})
```
{% endcode %}

## Next

When **Next** is called, it executes the next method in the stack that matches the current route. You can pass an error struct within the method for custom error handling.

{% code title="Signature" %}
```go
request.Next(err ...error)
```
{% endcode %}

{% code title="Example" %}
```go
app.Get("/", func(c *fiber.Ctx) {
  fmt.Println("1st route!")
  request.Next()
})

app.Get("*", func(c *fiber.Ctx) {
  fmt.Println("2nd route!")
  request.Next(fmt.Errorf("Some error"))
})

app.Get("/", func(c *fiber.Ctx) {
  fmt.Println(request.Error()) // => "Some error"
  fmt.Println("3rd route!")
  request.Send("Hello, World!")
})
```
{% endcode %}

## OriginalURL

Contains the original request URL.

{% code title="Signature" %}
```go
request.OriginalURL() string
```
{% endcode %}

{% code title="Example" %}
```go
// GET http://example.com/search?q=something

app.Get("/", func(c *fiber.Ctx) {
  request.OriginalURL() // "/search?q=something"
})
```
{% endcode %}

> _Returned value is only valid within the handler. Do not store any references.  
> Make copies or use the_ [_**`Immutable`**_](app.md#settings) _setting instead._ [_Read more..._](./#zero-allocation)

## Params

Method can be used to get the route parameters.

{% hint style="info" %}
Defaults to empty string \(`""`\), if the param **doesn't** exist.
{% endhint %}

{% code title="Signature" %}
```go
request.Params(param string) string
```
{% endcode %}

{% code title="Example" %}
```go
// GET http://example.com/user/fenny

app.Get("/user/:name", func(c *fiber.Ctx) {
  request.Params("name") // "fenny"
})
```
{% endcode %}

> _Returned value is only valid within the handler. Do not store any references.  
> Make copies or use the_ [_**`Immutable`**_](app.md#settings) _setting instead._ [_Read more..._](./#zero-allocation)\_\_

## Path

Contains the path part of the request URL. Optionally, you could override the path by passing a string.

{% code title="Signature" %}
```go
request.Path(override ...string) string
```
{% endcode %}

{% code title="Example" %}
```go
// GET http://example.com/users?sort=desc

app.Get("/users", func(c *fiber.Ctx) {
  request.Path() // "/users"
})
```
{% endcode %}

## Protocol

Contains the request protocol string: `http` or `https` for **TLS** requests.

{% code title="Signature" %}
```go
request.Protocol() string
```
{% endcode %}

{% code title="Example" %}
```go
// GET http://example.com

app.Get("/", func(c *fiber.Ctx) {
  request.Protocol() // "http"
})
```
{% endcode %}

## Query

This property is an object containing a property for each query string parameter in the route.

{% hint style="info" %}
If there is **no** query string, it returns an **empty string**.
{% endhint %}

{% code title="Signature" %}
```go
request.Query(parameter string) string
```
{% endcode %}

{% code title="Example" %}
```go
// GET http://example.com/shoes?order=desc&brand=nike

app.Get("/", func(c *fiber.Ctx) {
  request.Query("order") // "desc"
  request.Query("brand") // "nike"
})
```
{% endcode %}

> _Returned value is only valid within the handler. Do not store any references.  
> Make copies or use the_ [_**`Immutable`**_](app.md#settings) _setting instead._ [_Read more..._](./#zero-allocation)

## Range

An struct containg the type and a slice of ranges will be returned.

{% code title="Signature" %}
```go
request.Range(int size)
```
{% endcode %}

{% code title="Example" %}
```go
// Range: bytes=500-700, 700-900
app.Get("/", func(c *fiber.Ctx) {
  b := request.Range(1000)
  if b.Type == "bytes" {
      for r := range r.Ranges {
      fmt.Println(r)
      // [500, 700]
    }
  }
})
```
{% endcode %}

## Redirect

Redirects to the URL derived from the specified path, with specified status, a positive integer that corresponds to an HTTP status code.

{% hint style="info" %}
If **not** specified, status defaults to **302 Found**.
{% endhint %}

{% code title="Signature" %}
```go
request.Redirect(path string, status ...int)
```
{% endcode %}

{% code title="Example" %}
```go
app.Get("/", func(c *fiber.Ctx) {
  request.Redirect("/foo/bar")
  request.Redirect("../login")
  request.Redirect("http://example.com")
  request.Redirect("http://example.com", 301)
})
```
{% endcode %}

## Render

Renders a view with data and sends a `text/html` response. By default `Render` uses the default [**Go Template engine**](https://golang.org/pkg/html/template/). If you want to use another engine, please take a look at our [**Template middleware**](https://github.com/gofiber/template).

{% code title="Signature" %}
```go
request.Render(file string, data interface{}, layout ...string) error
```
{% endcode %}

## Route

Contains the matched [Route](https://pkg.go.dev/github.com/gofiber/fiber?tab=doc#Route) struct.

{% code title="Signature" %}
```go
request.Route() *Route
```
{% endcode %}

{% code title="Example" %}
```go
// http://localhost:8080/hello

app.Get("/hello", func(c *fiber.Ctx) {
  r := request.Route()
  fmt.Println(r.Method, r.Path, r.Params, r.Regexp, r.Handler)
})

app.Post("/:api?", func(c *fiber.Ctx) {
  request.Route()
  // => {GET /hello [] nil 0x7b49e0}
})
```
{% endcode %}

## SaveFile

Method is used to save **any** multipart file to disk.

{% code title="Signature" %}
```go
request.SaveFile(fh *multipart.FileHeader, path string)
```
{% endcode %}

{% code title="Example" %}
```go
app.Post("/", func(c *fiber.Ctx) {
  // Parse the multipart form:
  if form, err := request.MultipartForm(); err == nil {
    // => *multipart.Form

    // Get all files from "documents" key:
    files := form.File["documents"]
    // => []*multipart.FileHeader

    // Loop through files:
    for _, file := range files {
      fmt.Println(file.Filename, file.Size, file.Header["Content-Type"][0])
      // => "tutorial.pdf" 360641 "application/pdf"

      // Save the files to disk:
      request.SaveFile(file, fmt.Sprintf("./%s", file.Filename))
    }
  }
})
```
{% endcode %}

## Secure

A boolean property, that is `true` , if a **TLS** connection is established.

{% code title="Signature" %}
```go
request.Secure() bool
```
{% endcode %}

{% code title="Example" %}
```go
// Secure() method is equivalent to:
request.Protocol() == "https"
```
{% endcode %}

## Send

Sets the HTTP response body. The **Send** body can be of any type.

{% hint style="warning" %}
Send **doesn't** append like the [Write](https://fiber.wiki/context#write) method.
{% endhint %}

{% code title="Signature" %}
```go
request.Send(body ...interface{})
```
{% endcode %}

{% code title="Example" %}
```go
app.Get("/", func(c *fiber.Ctx) {
  request.Send("Hello, World!")         // => "Hello, World!"
  request.Send([]byte("Hello, World!")) // => "Hello, World!"
  request.Send(123)                     // => 123
})
```
{% endcode %}

Fiber also provides `SendBytes` ,`SendString` and `SendStream` methods for raw inputs.

{% hint style="success" %}
Use this, if you **don't need** type assertion, recommended for **faster** performance.
{% endhint %}

{% code title="Signature" %}
```go
request.SendBytes(b []byte)
request.SendString(s string)
request.SendStream(r io.Reader, s ...int)
```
{% endcode %}

{% code title="Example" %}
```go
app.Get("/", func(c *fiber.Ctx) {
  request.SendByte([]byte("Hello, World!"))
  // => "Hello, World!"

  request.SendString("Hello, World!")
  // => "Hello, World!"
  
  request.SendStream(bytes.NewReader([]byte("Hello, World!")))
  // => "Hello, World!"
})
```
{% endcode %}

## SendFile

Transfers the file from the given path. Sets the [Content-Type](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Type) response HTTP header field based on the **filenames** extension.

{% hint style="warning" %}
Method use **gzipping** by default, set it to **true** to disable.
{% endhint %}

{% code title="Signature" %}
```go
request.SendFile(path string, compress ...bool) error
```
{% endcode %}

{% code title="Example" %}
```go
app.Get("/not-found", func(c *fiber.Ctx) {
  if err := request.SendFile("./public/404.html"); err != nil {
    request.Next(err) // pass err to ErrorHandler
  }

  // Enable compression
  if err := request.SendFile("./static/index.html", true); err != nil {
    request.Next(err) // pass err to ErrorHandler
  }
})
```
{% endcode %}

## SendStatus

Sets the status code and the correct status message in the body, if the response body is **empty**.

{% hint style="success" %}
You can find all used status codes and messages [here](https://github.com/gofiber/fiber/blob/dffab20bcdf4f3597d2c74633a7705a517d2c8c2/utils.go#L183-L244).
{% endhint %}

{% code title="Signature" %}
```go
request.SendStatus(status int)
```
{% endcode %}

{% code title="Example" %}
```go
app.Get("/not-found", func(c *fiber.Ctx) {
  request.SendStatus(415)
  // => 415 "Unsupported Media Type"

  request.Send("Hello, World!")
  request.SendStatus(415)
  // => 415 "Hello, World!"
})
```
{% endcode %}

## Set

Sets the response’s HTTP header field to the specified `key`, `value`.

{% code title="Signature" %}
```go
request.Set(field, value string)
```
{% endcode %}

{% code title="Example" %}
```go
app.Get("/", func(c *fiber.Ctx) {
  request.Set("Content-Type", "text/plain")
  // => "Content-type: text/plain"
})
```
{% endcode %}

## Stale

[https://expressjs.com/en/4x/api.html\#req.fresh](https://expressjs.com/en/4x/api.html#req.fresh)

{% hint style="info" %}
Not implemented yet, pull requests are welcome!
{% endhint %}

## Status

Sets the HTTP status for the response.

{% hint style="info" %}
Method is a **chainable**.
{% endhint %}

{% code title="Signature" %}
```go
request.Status(status int)
```
{% endcode %}

{% code title="Example" %}
```go
app.Get("/", func(c *fiber.Ctx) {
  request.Status(200)
  request.Status(400).Send("Bad Request")
  request.Status(404).SendFile("./public/gopher.png")
})
```
{% endcode %}

## Subdomains

An array of subdomains in the domain name of the request.

The application property subdomain offset, which defaults to `2`, is used for determining the beginning of the subdomain segments.

{% code title="Signature" %}
```go
request.Subdomains(offset ...int) []string
```
{% endcode %}

{% code title="Example" %}
```go
// Host: "tobi.ferrets.example.com"

app.Get("/", func(c *fiber.Ctx) {
  request.Subdomains()  // ["ferrets", "tobi"]
  request.Subdomains(1) // ["tobi"]
})
```
{% endcode %}

## Type

Sets the [Content-Type](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Type) HTTP header to the MIME type listed [here](https://github.com/nginx/nginx/blob/master/conf/mime.types) specified by the file **extension**.

{% code title="Signature" %}
```go
request.Type(t string) string
```
{% endcode %}

{% code title="Example" %}
```go
app.Get("/", func(c *fiber.Ctx) {
  request.Type(".html") // => "text/html"
  request.Type("html")  // => "text/html"
  request.Type("json")  // => "application/json"
  request.Type("png")   // => "image/png"
})
```
{% endcode %}

## Vary

Adds the given header field to the [Vary](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Vary) response header. This will append the header, if not already listed, otherwise leaves it listed in the current location.

{% hint style="info" %}
Multiple fields are **allowed**.
{% endhint %}

{% code title="Signature" %}
```go
request.Vary(field ...string)
```
{% endcode %}

{% code title="Example" %}
```go
app.Get("/", func(c *fiber.Ctx) {
  request.Vary("Origin")     // => Vary: Origin
  request.Vary("User-Agent") // => Vary: Origin, User-Agent

  // No duplicates
  request.Vary("Origin") // => Vary: Origin, User-Agent

  request.Vary("Accept-Encoding", "Accept")
  // => Vary: Origin, User-Agent, Accept-Encoding, Accept
})
```
{% endcode %}

## Write

Appends **any** input to the HTTP body response.

{% code title="Signature" %}
```go
request.Write(body ...interface{})
```
{% endcode %}

{% code title="Example" %}
```go
app.Get("/", func(c *fiber.Ctx) {
  request.Write("Hello, ")         // => "Hello, "
  request.Write([]byte("World! ")) // => "Hello, World! "
  request.Write(123)               // => "Hello, World! 123"
})
```
{% endcode %}

## XHR

A Boolean property, that is `true`, if the request’s [X-Requested-With](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers) header field is [XMLHttpRequest](https://developer.mozilla.org/en-US/docs/Web/API/XMLHttpRequest), indicating that the request was issued by a client library \(such as [jQuery](https://api.jquery.com/jQuery.ajax/)\).

{% code title="Signature" %}
```go
request.XHR() bool
```
{% endcode %}

{% code title="Example" %}
```go
// X-Requested-With: XMLHttpRequest

app.Get("/", func(c *fiber.Ctx) {
  request.XHR() // true
})
```
{% endcode %}
