`NOTE:` Be sure your rails version is greater than or equal to 5.0.0 by running `rails -v`

We'll start off by generating a new rails app and creating the database:
```ruby
rails new test-app
rails db:create
```
Uncomment out the redis gem in your Gemfile and `bundle install`:
```ruby 
gem 'redis', '~> 3.0'
```
Mount ActionCable's route in the routes file:
```ruby
mount ActionCable.server => '/cable'
```
Add the ActionCable meta tag to the head of your application.html.erb
```html
<%= action_cable_meta_tag %>
```

***

Now we'll setup Devise and our User model.
First add the Devise to the Gemfile and bundle:
```ruby
gem 'devise'
```
Then run the Devise installer:
```bash
$ rails generate devise:install
```
And then generate the User model using devise and migrate:
```bash
$ rails generate devise User
$ rails db:migrate
```

***

We'll then use HighVoltage to setup a static page buy adding it to the Gemfile and running bundler:
```ruby
gem 'high_voltage'
```
Now that HighVoltage is installed, let's create a static page:
```html
<!-- app/views/pages/home.html.erb -->
<div id="homeContainer">
  <% if user_signed_in? %>
    <h1>Chat</h1>
  <% else %>
    <%= link_to new_user_session_path do %>
      <h1>Chat</h1>
    <% end %>
  <% end %>
</div>
```
And let's add it as out root route:
```ruby
root to: 'high_voltage/pages#show', id: 'home'
```