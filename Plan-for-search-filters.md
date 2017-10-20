```rb
search = Business.search "korean"
ids = search.response.dig('hits', 'hits')&.map {|hit| hit['_id']}
Business.where(id: ids)
```

#### coordinates


#### rating


#### price


#### categories
- jsonb how to search?

```
  def joint_categories
    @joint_categories ||= categories.reduce([]) {|list, category| list + category.values }.join(',').downcase
  end
```