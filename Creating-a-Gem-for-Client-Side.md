## Create Gem

Create a new gem via bundler.
```bash
$ bundle gem name-of-gem
```

### .gemspec file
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

## Changing Folder Structure
Your core ruby code will live in the `lib/` folder.  Your app will start with a `lib/angular/float/box/version.rb` and a `lib/angular/float/box.rb`.  You will notice that hyphens in your gems name, e.g., "angular-float-box", are interpreted as sub-folders.  I don't like this structure, so I will be changing the path to my `version.rb` to `lib/float-box-angular/version.rb` and similarly change the path to my `box.rb` to `lib/angular-float-box.rb`.  If you **didn't** decide to change the folder name structure like I just did, you can ignore this section.

To complete the change of folder structure we just did, we will have to make some changes in our application.  Your best bet is to search the directory for the old structure 
```
cmd + shift + f: angular/float/box
```
Change anywhere you find this to `angular-float-box`.  Then do one more full app search.
```
cmd + shift + f: Angular::Float::Box
```
Change anywhere you find this to `AngularFloatBox`

## Set version
To set the version, open the `lib/angular-float-box/version.rb` and set the version.
```ruby
module AngularFloatBox
  VERSION = "0.1.0"
end
```

## Add JS and CSS

### angular-float-box.rb
Before adding a assets, you will need to setup the Rails Engine in the `lib/angular-float-box.rb`
```ruby
require "angular-float-box/version"

module AngularFloatBox
  class Engine < ::Rails::Engine; end
end
```

### JS
Your JS will live in an `vendor/assets/javascripts` folder.  I like to name may assets the same as the application so when I require them in applications there is a consistency.  So for this application I will make a `vendor/assets/javascripts/angular-float-box.js`

```js
console.log('angular-float-box is running')
```

### CSS or SASS
I personally like to write my CSS through SASS, so I will be using a .scss file.  Similar to the JS file, the scss file will live in the path `vendor/assets/stylesheets/angular-float-box.css.scss`
```css
.angular-float-box {
  background-color: yellow;
}
```

## Get Working Locally
Now that we have a basic front-end gem, we can test it locally on another rails application.

### Add to Gemfile
Open the `Gemfile` of another Rails application, and add the gem with a `path:` to the local location of the gem.
```ruby
gem 'angular-float-box', path: "/Users/alexandermcritchie/angular-float-box"
```

### Require JS
In the other Rails application's `app/assets/javascripts/application.js` add the following require
```js
//= require angular-float-box
```

### Require CSS
In the other Rails application's `app/assets/stylesheets/application.css.scss` add the following require
```scss
*= require angular-float-box
```

### Bundle
You are now ready to test the gem.  `$ bundle` the application then start up the server.  You should now see the  gems JS and CSS running in this application.

## Minify Assets

### JS
To minify JS, we can use a web application.  For example [https://jscompress.com/](https://jscompress.com/).  Just paste your JS, compress the code then paste it into a min file `vendor/assets/javascripts/angular-float-box.min.js`

### CSS
To minify SASS, run the following command from the root directory of the gem.  Make sure to update the `vendor/assets/stylesheets/angular-float-box.css.scss` and `vendor/assets/stylesheets/angular-float-box.min.css` to the appropriate paths for your assets.
```bash
$ sass --watch vendor/assets/stylesheets/angular-float-box.css.scss:vendor/assets/stylesheets/angular-float-box.min.css --style compressed
```

### Requiring Minified Assets
To require the minified version of the gem's assets, just add the `.min` extension at the end of the require lines.
##### JS
```js
//= require angular-float-box.min
```
##### SCSS
```scss
*= require angular-float-box.min
```

## Publish Gem

### rake release
Update the `version.rb`.

Push changes to github.

`$ rake release` will push the gem to your publisher.
```bash
AlexMcRchiesMBP:angular-float-box alexandermcritchie$ rake release
angular-float-box 0.1.2 built to pkg/angular-float-box-0.1.2.gem.
Tagged v0.1.2.
Pushed git commits and tags.
Pushed angular-float-box 0.1.2 to https://rubygems.org
```



### Choosing a Publisher
In the `.specgem` update the `allowed_push_host` to where you where you will be pushing your gem for publishing.  For this example, we will be publishing to [rubygems.org](rubygems.org).

```gemspec
spec.metadata['allowed_push_host'] = "https://rubygems.org"
```

### Build the Gem

```bash
$ gem build angular-float-box.gemspec 
```

### Push Gem

```bash
$ gem push angular-float-box-0.1.0.gem 
```




