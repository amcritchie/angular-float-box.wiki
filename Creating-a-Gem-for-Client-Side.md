# Create the Gem

Create a new gem via bundler.
```bash
$ bundle gem name-of-gem
```

## .gemspec file
Open the new directory's `name-of-gem.gemspec` file. and update the TODOs

```gemspec
  spec.name          = "angular-float-box"
  spec.version       = AngularFloatBox::VERSION
  spec.authors       = ["Alexander Mcritchie"]
  spec.email         = ["amcritchie@gmail.com"]

  spec.summary       = %q{Angular CRUD container framework.}
  spec.description   = %q{Framework for building a mobile responsive angular CRUD container with layouts for create, read and update views as well as a handful of features for good UX.}
  spec.homepage      = "https://github.com/amcritchie/angular-float-box"
  spec.license       = "MIT"
```

In the `.specgem` you will also want to update the `allowed_push_host` to where you where you will be pushing your gem for publishing.

```gemspec
spec.metadata['allowed_push_host'] = "https://rubygems.org"
```