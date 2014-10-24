Create an initializer file in your app inside `config/initializers` and set the `sublime_video_token`:

```ruby
Rails.application.config.to_prepare do
  Qbrick::Engine.configure do
    # Get the token from the MySites section on the sublime video site
    config.sublime_video_token = '123abcd'
  end
end
```

Require the sublime javascript with the following helper:

```ruby
# in your application layout in the head section
sublime_video_include_tag
```
