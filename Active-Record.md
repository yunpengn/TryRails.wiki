## Introduction
1. Active Record is mapping between objects (the application layer for your programming "objects" in the Ruby OOP, which is called model in Rails) and the database scheme (which are the tables in POstgreSQL or MySQL).
2. Active Record is implemented by a technique called ORM (Object Relational Mapping).
3. The benefit of Active Record is that programmers do not even need to touch the SQL query statement. In simple programming, we believe we can encapsulate the data, behaviours and actions together. However, in application developement, data are not stored in the program segment itself. They are stored in the database, which is PostgreSQL in our case.

### Naming convention in Active Record
1. controller name - books, model name - book, database table name - book, class name - book
What if the name has more than 1 word: model class name should be in camel case form, database table name should be seperated by underscores. For example, model / class name - BookClub, database table name - book_clubs (still the same plural/singular form)
2. Scheme name (or the names of every column in the database tables): 
- Foreign key - singularized_table_name_id, like another table is called "item" then the foreign key is named as "item_id";
- Primary key - in each table, the first column is always called "id", which is the primary key.
- Other keys - always at least include "created_at" timestamp, "updated_at" timestamp, lock_version, type, <associate_name>_type (the type of the object in the table which the current table has foreign keys), <table_name>_count (the number of associated objects of a certain foreign key table).
For example, in the introduction chapter of official Rails Guide, the articles table has a comments_count column.

### CRUD (Create, Read, Update, Delete)<br>
1. How to create an object?
1st way:
```
user = User.create(name: "Zhang Ming", job: "Teacher")
```

2nd way:
```
user = User.new;
user.name = "Zhang Ming";
user.job = "Teacher";
```

3rd way:
```
user = User.new do |i|
	i.name = "Zhang Ming"
	i.job = "Teacher"
end
```

2. How to read all objects or any one of them?
```
@users = User.all
@first_user = User.first
@david_user = User.find_by(name: "David")
```

Practice: Waht does the following statement mean?
```
@some_users = User.where(job: "Software Engineer").order(created_at: :desc)
```
Change it to SQL query: SELECT * FROM Users WHERE job = "Software Engineering" ORDER BY created_at DESC

3. How to update an object
First, we find it: ```@user = User.find_by(name: "David")```
Then, a few ways: 1) ```user.name = "Li Lei"```		2) ```user.update(name: "Li Lei")```

What if I want to update every object?
```User.update_all "length = 3, age = 10"```

4. How to delete an object
```
@user = User.find_by(name: "David")
@user.destroy
```

## Active Record Migration
1. Active Record Migration is indeed database migration (database maintanence work, like creating new tables, updating existing tables).
2. Each migration brings a new version of the database schema.
3.`_rake_ can both do migration forward and backward (rollback).
The following kinds of rake bash command are usual:
```
rails generate migration AddDetailsToProduct price: decimal name: string
rails generate migration AddUserRefToProduct user:references
rails generate migration CreaeJoinTableUserProduct user product
```

#### Model Generator
Model generator will create a migration automatically for a class.
```
rails generate model Customer name:string age:int
```

#### Passing Modifiers
```
rails generate migration AddDetailsToProducts 'price:decimal{5,2}' supplier:references{polymorphic}
```
is equivalent to
```
class AddDetailsToProducts < ActiveRecord::Migration[5.0]
  def change
    add_column :products, :price, :decimal, precision: 5, scale: 2
    add_reference :products, :supplier, polymorphic: true
  end
end
```

#### Method of migration
create_table, create_join_table, change_table, change_column (cannot be reversed automatically), change_column_null, change_column_default, remove_column

#### Column modifiers
limit, precision, scale, polymorphic, null, default, index, comment

#### Foreign keys
add_foreign_key, remove_foreign_key

#### How to get rid of helper (write SQL query statement by yourself)
Product.connection.execute("SELECT * FROM Users WHERE id = 10")

### Reversible migration
Either use change method or write up/down by yourself.

### Run a migration
rails db:mirgrate/rollback

### Set up the database
```
rails db:setup/drop/reset (drop + setup)
rails db:migrate RAILS_ENV=test
```

## Active Record Validation
Active Record validatino are usually written in models.

```
class User < ApplicationRecord
	validates :name, presence: true, length: {minimum: 3}, uniqueness: true
end
```

- The save / update method will return false when the validation fails.
- The alternatives are save! / update! methods. These two alternatives are even stricter, when the validation fails, they throw exception ActiveRecord::InvalidRecord instead of return false.


