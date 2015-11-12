## Creating a Person/Contact
```ruby
p = Highrise::Person.new(name: 'Test User', contact_data: { email_addresses: [ { address: 'test@example.com', location: 'Work' } ] })
p.save
```
thanks to [@moxie](https://github.com/moxie) from [#41](https://github.com/tapajos/highrise/issues/41);
