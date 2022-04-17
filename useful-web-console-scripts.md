# Web console cheatsheet
![Screenshot from 2022-04-17 17-06-57](https://user-images.githubusercontent.com/35935196/163732113-3e059e0c-751b-4602-9217-8c57b75947cb.png)

### View total domain storage usage
``` ruby
number_to_human_size(Subdomain.all.pluck(:name).push('public').map{|name| Apartment::Tenant.switch(name) { ActiveStorage::Blob.all.pluck(:byte_size).sum }   }.inject(0, :+))
```

### View total visits
``` ruby
Subdomain.all.pluck(:name).map{|name| Apartment::Tenant.switch(name){ {name: name, visits: Ahoy::Visit.all.size} }  }.map{|h| h[:visits]}.inject(0, :+)
```