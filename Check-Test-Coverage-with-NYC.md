Setting up test coverage can give you great insights into how well tested your application is but also allows you to publish figures so that your users can see you are committed to building a quality application.

```nyc --reporter=lcov --reporter=html npm run unit-tests```

```nyc report```