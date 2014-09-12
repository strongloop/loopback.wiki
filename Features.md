# Features of LoopBack

**NOTE**: This needs to be updated.

### Quickly create model

 - Create your backend scaffolding with a couple commands

[See the docs for more information](http://docs.strongloop.com/loopback/#command-line-tool)

```sh
slc loopback project my-backend
slc loopback model product
```

### Persist Data

 - Persist data from your mobile app to LoopBack
 - Works with existing data and several databases

```js
// node.js (server)
MyProduct = loopback.Model.extend('my-product');
app.model(MyProduct);

MyProduct.create({
  name: 'Pencil',
  price: 0.99
});
```
```js
// browser
MyProduct.create({
  name: 'Pencil',
  price: 0.99
});
```
```objective-c
// iOS
[MyProduct createWithDictionary:@{
  @"name": @"Pencil",
  @"price": @0.99
}]
```
```java
// java
MyProduct pencil = new MyProduct();
pencil.name = "Pencil";
pencil.price = 0.99;
MyProduct.create(pencil);
```

### Query Data

 - Run ad-hoc queries directly from your mobile app.
 - Allow your users to create dynamic queries
 - Filter results by geo location

```js
// node.js (server)
MyProduct.find({
  where: {price: {lt: 100}},
  order: 'price ASC',
  limit: 3
}, function(err, products) {
  // err => an error if one occurred
  // products => an array of product objects
});
```

### Integrate Existing Data
 
 - Integrate with your existing database or data services
 - LoopBack supports MySQL, MongoDB, Oracle, and many other databases

### Explore your REST API

 - Explore and test your LoopBack REST API
 - Inspect your data, add test data, view all available APIs

### Manage Users

 - Full registration flow, password reset, email verification
 - Integrate with your existing identity systems

```js
// node.js (server)
User.create({
  email: 'foo@bar.com',
  password: 'secret'
});
```
```objective-c
// iOS (doesnt exist yet)
[User createWithDictionary: @{
  @"email": @"foo@bar.com",
  @"password": @"secret"
}];
```

### Manage Push Notifications

 - Schedule and Send Push notifications from clients and servers


```js
// node.js (server)
Push.send({
  channel: 'my-channel',
  text: 'hello world'
});
```
```objective-c
// iOS (doesnt exist yet)
[Push send: @{
  @"channel": @"my-channel",
  @"text": @"hello world"
}];
```

### Extend LoopBack

 - Write your own modules or use any of the 40,000 modules on npm
 - LoopBack is built on top of Express, so anything possible with Express is possible with LoopBack


