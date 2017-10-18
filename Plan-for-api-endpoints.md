## Yelp API

#### Search

```
/yelp?location=washingtondc
/yelp?latitude=38.8977&longitude=-77.0365
/yelp?location=washingtondc&term=sushi
```

#### Business

```
/yelp/bul-washington
```

#### Review

```
/yelp/bul-washington/reviews
```

## My API

```
/businesses # all
/businesses?price=2 # with some filters
/businesses/:yelp_uid
/businesses/:yelp_uid/reviews
```