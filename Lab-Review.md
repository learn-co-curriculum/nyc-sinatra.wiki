# Lab Review
nyc-sinatra

## Lab Purpose:
1. Use Active Record associations
2. Build a form that sends data to your database



## Preparation:
To speed up your lab setup so you can get to the good stuff.

####Migrations:
```ruby
class CreateFigureTable < ActiveRecord::Migration
  def change
    create_table :figures do |t|
      t.string :name
    end
  end
end
```
```ruby
class CreateTitles < ActiveRecord::Migration
  def change
    create_table :titles do |t|
      t.string :name
    end
  end
end
```
```ruby
class CreateRoles < ActiveRecord::Migration
  def change
    create_table :roles do |t|
      t.integer :title_id 
      t.integer :figure_id
    end
  end
end
```

Now that we have our schema created we need to build the associations between each Model.

####Models:
* Landmarks belongs\_to figure who built it
* figures has\_many titles
* titles has\_many figures

```ruby
class Figure <ActiveRecord::Base
has_many :titles, through: :roles
has_many :landmarks
end
```
```ruby
class Title <ActiveRecord::Base
has_many :figures, through: :roles
end
```
```ruby
class Roles <ActiveRecord::Base
has_many :titles
has_many :figures
end
```
```ruby
class Landmark <ActiveRecord::Base
end
```




### Forms
- In this lab you need to build a form to create a new Landmark, Title or Figure. 
- You will build these forms using regular HTML

-----------
- For the forms you want to make sure that students understand how the form data gets sent back to the server.
- Pay special attention to the form ACTION and form METHOD.
- Building Params up inside of your form so that you can easily access this data in your controller.
```html
<h1>Add a new Landmark:</h1>
<form action="/landmarks" method="POST">
  <label for="landmark_name">Name</label><br>
  <input id="landmark_name" type="text" name="landmark[name]" /><br>
  <label for="landmark_year_completed">Year Completed</label><br>
  <input id="landmark_year_completed" type="text" name="landmark[year_completed]" /><br>

  <input type="submit" value="Create New Landmark">
</form>
```


