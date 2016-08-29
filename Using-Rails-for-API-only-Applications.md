## MIME-types accepted by Rails
- Mime (Multipurpose Internet Mail Extensions)

```bash
pry(main)> ap Mime::SET.collect(&:to_s)
[
    [ 0] "text/html",
    [ 1] "text/plain",
    [ 2] "text/javascript",
    [ 3] "text/css",
    [ 4] "text/calendar",
    [ 5] "text/csv",
    [ 6] "text/vcard",
    [ 7] "image/png",
    [ 8] "image/jpeg",
    [ 9] "image/gif",
    [10] "image/bmp",
    [11] "image/tiff",
    [12] "image/svg+xml",
    [13] "video/mpeg",
    [14] "application/xml",
    [15] "application/rss+xml",
    [16] "application/atom+xml",
    [17] "application/x-yaml",
    [18] "multipart/form-data",
    [19] "application/x-www-form-urlencoded",
    [20] "application/json",
    [21] "application/pdf",
    [22] "application/zip",
    [23] "application/gzip"
]
=> nil
```

## Common API patterns
- `api.example.com`
- `example.com/api/`
- `example.com/api/v1`

### the API version through HTTP Headers.
- advantages:
  + Removes the version from the URL

---

## Resources 
- [https://github.com/rails-api/active_model_serializers](https://github.com/rails-api/active_model_serializers)
- [Using Rails for API-only Applications](http://edgeguides.rubyonrails.org/api_app.html) by Rails Guides
- [Responding with JSON in Rails](https://www.leighhalliday.com/responding-with-json-in-rails) by Leigh Halliday
- [綺麗なAPI速習会](http://qiita.com/shimastripe/items/e9b0e1f8f8d77b89373f) by Wantedly
- [How to Make a Rails 5 App API-Only](https://hashrocket.com/blog/posts/how-to-make-rails-5-api-only) by The Hashrocket Blog
- [API on Rails tutorial](http://apionrails.icalialabs.com/book/chapter_one) by Abraham Kuri Vargas
- [Exploring Microservices Architecture on Heroku](https://blog.codeship.com/exploring-microservices-architecture-on-heroku/) by codeship
- [ActiveRecord Strict Validations, Minitest, and Shoulda](https://mattbrictson.com/strict-validations-minitest-and-shoulda) by Matt Brictson
- [Creating Rails 5 API only application following JSON:API specification](https://www.simplify.ba/articles/2016/06/18/creating-rails5-api-only-application-following-jsonapi-specification/) by simplify.ba
- [Building the Perfect Rails 5 API Only App](http://sourcey.com/building-the-prefect-rails-5-api-only-app/) by Kam Low