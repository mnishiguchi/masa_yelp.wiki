## Geocode

```
Geokit::Geocoders::GoogleGeocoder.geocode "white house"
```

## By geokit scopes
- https://github.com/geokit/geokit-rails#new-scopes-to-use

#### Order by distance

```
# - by_distance[latitude], by_distance[longitude]
# - by_distance[location]

Business.by_distance(origin: [38.0877, -77.0365])
Business.by_distance(origin: "white house, washington, dc")
```

```
curl -X GET lvh.me:3000/v1/businesses \
  -d 'by_distance[latitude]=38.0877' \
  -d 'by_distance[longitude]=-77.0365'
```

```
curl -X GET lvh.me:3000/v1/businesses \
  -d 'within[distance]=30' \
  -d 'within[latitude]=38.0877' \
  -d 'within[longitude]=-77.0365'
```

#### Find by radius

```
# - within[latitude], within[longitude]
# - within[location]
Business.within(50, origin: [38.0877, -77.0365])
Business.within(50, origin: "white house, washington, dc")
```



## By ransack search matchers
- https://github.com/activerecord-hackery/ransack#search-matchers

#### rating

```
curl -X GET lvh.me:3000/v1/businesses \
  -d 'q[rating_gt]=3'
```

#### price

```
curl -X GET lvh.me:3000/v1/businesses \
  -d 'q[price_lt]=3'
```

#### categories

```
curl -X GET lvh.me:3000/v1/businesses \
  -d 'q[categories_cont]=bbq'
```