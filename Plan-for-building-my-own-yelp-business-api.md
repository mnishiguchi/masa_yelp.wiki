## Business model
- use `yelp_uid` instead of `id`

```
# keys taken directly from yelp
:name, :image_url, :url, :categories, :rating, :coordinates, :price, :location, :phone, :display_phone
```

- http://edgeguides.rubyonrails.org/active_record_postgresql.html#array
- https://stackoverflow.com/a/17480071/3837223 

```
# Generate model and migration
rails g model business yelp_uid name image_url url categories rating price phone display_phone coordinates location
```

```rb
# Adjustment for data types
coordinates: jsonb
location: jsonb
categories: array of jsonb
```

```rb
# Simulating model creation
Business = Class.new(OpenStruct)
models = yelp_businesses.map do |business|
  params = business.slice(:name, :image_url, :url, :categories, :rating, :price, :phone, :display_phone, :coordinates, :location).merge(
  	yelp_uid: business[:id]
  )

  Business.new(params)
end
```

## Review model
- I am not going to make Review model.
- I can fetch reviews from yelp on demand and process the json.

```
# Response from yelp
- a hash with "reviews" key => array of reviews

# Keys for each review hash
url
text
rating:int
user:json
timeCreated
```