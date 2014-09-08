_ Trying to consolidate the pain points I've been hitting in one place._

loopback-sdk-angular
---------
* Url of the API is hardcoded when the angular sdk js is generated, which makes it hard to work with a local version of the API or a test server. [Pull Request](https://github.com/strongloop/loopback-sdk-angular/pull/65)
* Only local auth works, 3rd party auth isn't supported because no endpoints for things like /auth/google are generated. [Issue](https://github.com/strongloop/loopback-sdk-angular/issues/74)

