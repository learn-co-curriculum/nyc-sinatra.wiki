# Lab Review


#### Lab Purpose:
1. Use Active Record associations
2. Build a form that sends data to your database



### Preperation:
To speed up your lab setup so you can get to the good stuff.

Migrations:
```
class CreateFigureTable < ActiveRecord::Migration
  def change
    create_table :figures do |t|
      t.string :name
    end
  end
end
```
```
class CreateTitles < ActiveRecord::Migration
  def change
    create_table :titles do |t|
      t.string :name
    end
  end
end
```
```
class CreateRoles < ActiveRecord::Migration
  def change
    create_table :roles do |t|
      t.integer :title_id 
      t.integer :figure_id
    end
  end
end
```