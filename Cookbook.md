## Creating a Person/Contact
```ruby
p = Highrise::Person.new(name: 'Test User', contact_data: { email_addresses: [ { address: 'test@example.com', location: 'Work' } ] })
p.save
```
thanks to [@moxie](https://github.com/moxie) from [#41](https://github.com/tapajos/highrise/issues/41);



# Reference Links
* [Full Samples at Dropbox.md](https://www.dropbox.com/sh/hckqzeeexk0l4sa/84W-DzCLRz/programming/ruby_highrise_api.md) from [@rlpowell](https://github.com/rlpowell)