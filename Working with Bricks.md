## Configuring custom styles for bricks

Implement the `available_display_styles` on a brick model and return an array of css classnames: `['module-big', 'module-small']`. These styles can be applied to a brick instance through the UI. In the frontend, use `to_style_class` to get the configured styles:

```haml
%my-brick{ class: brick.to_style_class }
  = brick.text # ... etc
```

After setting up display styles in specific model add your translations
for the UI dropdown. E.g. you've added display styles to the TextBrick model:

```yaml
de:
  text_brick:
    display_styles:
      style1: 'My Style 1'
      style2: 'My Style 2'
```

## Configuring Grid settings for Bricks

Include the Qbrick::Gridded Module on every Brick you want to display in a grid. Default grid options are 1 to 12 (representing columns) wich can be configured via the class method `available_grid_sizes` (should return an array of integers).
Each instance of a gridded class will have a method `gridded?` wich returns true if a column size is set.

If the Gridded Module is added to a Custom Brick, it should provide a col_count integer field with default value 0.

```ruby
add_column :your_awesome_brick, :col_count, :integer, default: 0
```

## Adding custom components with placeholder bricks

* Save your partial in `views/qbrick/placeholder_bricks/partials/_your_partial.html.haml`
* Add translations for your partial in `config/locales/models/qbrick/placeholder_brick/locale.yml`

```yaml
de:
  your_partial: Your Partial
```

## Invalidating placeholder bricks containing other models on model changes

Include the TouchPlaceholders module if your model is used within a
placeholder brick and define which templates it appears in:

```ruby
class Dummy < ActiveRecord::Base
  include Qbrick::TouchPlaceholders
  placeholder_templates 'some_template', 'some_other_template'
end
```
