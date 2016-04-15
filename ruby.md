## Ruby/Rails:
* Use gem installer
* HttParty is a good rest client library
* Bundler (Bundler.io) is good dependency manager - claims to be good with managing versions
  * gemfile is where you specify dependencies
* Controllers contain actions
  * actions specify logic that will be executed when a route is hit with  an http method (GET, POST etc)
* By convention Controller names are plural while Model names are singular
* Spec + Capybara can be used for some intuitive testing
  * Cabpybara is acceptance testing framework (tries to simulate how a user would interact with the system)
  * Spec is just another way of writing unit tests