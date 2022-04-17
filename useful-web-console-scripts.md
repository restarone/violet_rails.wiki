# Web console cheatsheet

### View total domain storage usage
``` ruby
number_to_human_size(Subdomain.all.pluck(:name).map{|name| Apartment::Tenant.switch(name) { ActiveStorage::Blob.all.pluck(:byte_size).sum }   }.inject(0, :+))
```