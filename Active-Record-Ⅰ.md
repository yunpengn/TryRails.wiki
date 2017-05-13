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
        validates :age, presence: true
end

User.create(name: 'Zhang Ming').valid?   # True
User.create(name: nil).valid?             # False
```

- The save / update method will return false when the validation fails.
- The alternatives are save! / update! methods. These two alternatives are even stricter, when the validation fails, they throw exception ActiveRecord::InvalidRecord instead of return false.
- Notice: We say that validations are usually written in models. However, you can write them in controllers as well. However, that usually will make your app difficult to maintain and test.
- Client-side validations are usually done with JavaScript. The pros is that it can provide immediate feedback (meaning that before the form is submitted). However, they are insecured and can be walked around easily. Therefore, all these validations should be done again after the form is submitted.
- So, why do we write it in the models? Because, when the form is submitted and the controller action ```create``` is called, a new row has not been added to the database. When the controller action ```create``` tries to call the ```save``` method, the validation in the model is performed. If the validation is successful, the ```save``` method returns true and creates a record in the database.

## A Pro Tip on how to learn Rails interactively
Use Rails console (based on IRB, interactive Ruby shell). However, it should run in the repository where there already exists a can-work Rails app. It will tell you the interaction between Rails Active Record and the database of that existing app. See the example below:
```
irb(main):004:0> art = Article.new(Hash["title" => "Title is this one", "content" => "That is content"])
=> #<Article id: nil, title: "Title is this one", content: "That is content", created_at: nil, updated_at: nil>
irb(main):005:0> art.new_record?
=> true
irb(main):006:0> art.save
   (21.3ms)  begin transaction
  SQL (15.6ms)  INSERT INTO "articles" ("title", "content", "created_at", "updated_at") VALUES (?, ?, ?, ?)  [["title", "Title is this one"], ["content", "That is content"], ["created_at", 2017-05-11 17:27:51 UTC], ["updated_at", 2017-05-11 17:27:51 UTC]]
   (21.8ms)  commit transaction
=> true
irb(main):007:0> art.new_record?
=> false
```
You can also do more in Rails console (it will save to the actual database, so avoid doing so in a production environment):
```
irb(main):008:0> another = Article.find(1)
  Article Load (0.0ms)  SELECT  "articles".* FROM "articles" WHERE "articles"."id" = ? LIMIT ?  [["id", 1], ["LIMIT", 1]]
=> #<Article id: 1, title: "123324", content: "34wfds", created_at: "2017-05-09 19:33:58", updated_at: "2017-05-10 05:42:07">
irb(main):009:0> another = Article.count
   (0.0ms)  SELECT COUNT(*) FROM "articles"
=> 3
```
We try to fail the validation:
```
irb(main):010:0> art = Article.new(Hash["title" => "T", "content" => "That is content"])
=> #<Article id: nil, title: "T", content: "That is content", created_at: nil, updated_at: nil>
irb(main):011:0> art.new_record?
=> true
irb(main):012:0> art.save
   (0.0ms)  begin transaction
   (0.0ms)  rollback transaction
=> false
```

- Another side note: Rails is smart enough to make new and save into one action, ```create```, which is similar to the one you define by yourself in controllers.
- Not all methods will trigger validations, the following are examples (that do not trigger validations): ```increment!, increment_counter, decrement!, decrement_counter, toggle!, touch, update_all, update_attribute, update_column, update_columns, update_counters```
- If there are errors, they can be printed by accessing ```<obj_name>.errors.messsages``` or ```<obj_name>.errors.full_messsages```, which is a collection of all strings representing the errors occured. Different from PHP, these errors are not represented by some magic number, they are human-readable.
```
irb(main):018:0> art.errors
=> #<ActiveModel::Errors:0x000000078b31f0 @base=#<Article id: nil, title: "T", content: "That is content", created_at: nil, updated_at: nil>, @messages={:title=>["is too short (minimum is 3 characters)"]}, @details={:title=>[{:error=>:too_short, :count=>3}]}>
irb(main):019:0> art.errors.messages
=> {:title=>["is too short (minimum is 3 characters)"]}
irb(main):020:0> art.errors.full_messages
=> ["Title is too short (minimum is 3 characters)"]
irb(main):021:0> art.errors.count
=> 1
```
- You can modify ```save``` to skip validation: ```art.save(validate: false)```
- Use ```<obj_name>.errors[:<attr_name>] to inspect whether a certain attribute causes errors.

### Validation helpers
- Validation helpers has ```:on``` and ```:message``` options, which define when the validation should be run and what message should be added to the errors collection if it fails, respectively. ```:on``` takes either ```:create``` or ```:update```. When ```:message``` is not specified, the default message will be printed.
- Useful helpers: acceptance, validates_associated, confirmation, exclusion, format, inclusion, length, numericality (:greater_than, :greater_than_or_equal_to, :equal_to, :less_than, :less_than_or_equal_to, :other_than, :odd, :even, :allow_nil, :only_integer), presence, inverse_of, absence, uniqueness
- Use ```validates_with``` to write your validation helper class, like this one:
```
class MyValidator < ActiveRecord::Validator
    def validate(record)
        if (record.age > 19)
            record.errors[:base] << "This person is too young."
        end
    end
end

class Person < ApplicationRecord
    validates_with MyValidator
end
```
In a word, to use ```validates_with```, you have to make your own class to inherit from ActiveRecord::Validator and has a method validate(record)
- Use ```validates_each``` to validate the given attributes with a block which has three parameters, record, attr, value.

### Validation options
- :allow_nil, :allow_blank, :message (can have placeholders inside like %{value}, %{attribute}, %{model}), :on (can tak either or both create / update)
- For :on, notice that you can also use custom methods other than create / update, but then you have to trigger them manually by using <obj_name>.valid?, invalid? or save

### Strict validation
- :strict can either be an option for a certain validation helper or become another option alone. Like this one:
```
class Person < ApplicationRecord
    vaidates :name, presence: {strict: true}
end
```
Or, this one:
```
class Person < ApplicationRecord
    validates :age, presence: true, numericality: true, strict: AgeException
end
```

### Conditional Validation
- Use :if or :unless with a string, symbol, Proc or array.
- See the following examples
1. Use a symbol
```
class Order < ApplicationRecord
    validates :card_number, presence: true, if: :paid_with_card?

    def paid_with_card
        payment_mode == "card"
    end
end
```
2. Use a Proc
```
class Account < ApplicationRecord
   validates :password, confirmation: true, unless: Proc.new { |a| a.password.blank? }
end
```
3. Use group conditional validation
```
class User < ApplicationRecord
   with_options if: :is_admin? do |usr|
       usr.validates :username, presence: true
       usr.validates :passsword, length: { minimum: 10 }
   end
end
```
4. Use combined conditional validation
```
class Computer < ApplicationRecord
   validates :mouse, presence: true, if: ["market.retail?", :desktop],
                     unless: Proc.new { |c| c.trackpad.present? }
end
```

### More about custom validation
- If you want to validate only one attribute, use validate_with
```
class MatricValidator < ActiveModel::Validator
    def validate(record)
        unless record.matric_num.starts_with? 'A'
            record.errors[:matric_num] << 'Students matriculated after AY2014/2015 should have a matriculation number starting with the letter A.'
        end
    end
end

class Student < ApplicationRecord
    include ActiveModel::Validator
    validates_with MatricValidator
end 
```
- If you want to validate each attribute, use a sub-class of EachValidator
```
class InfoValidator < ActiveModel:EachValidator
    def validate_each(record, attr, value)
        if value.is_nil?
            record.errors[:attr] << (option[:messages] || "should not be blank.")
        end
    end
end

class Student < ApplicationRecord
    validates :name, :email, :age, info: true
end
```
- Use a custom method directly instead (notice that we use <code>validate</code> instead of <code>validates</code> here)
```
class Invoice < ApplicationRecord
    validate :expiry_date_before_today，：discount_too_much, on: :create

    def expiry_date_before_today
        if expiry_date.present? && expiry_date < Date.today
            errors.add(:expiry_date, "Expiry date should not be earlier than today.")
        end
    end

    def discount_too_much
        if discount.present? && discount >= price
            errors.add(:discount, "The discount value should be smaller than the price.")
        end
    end
end
```

### Errors returned by validations
- Use <obj_name>.errors to get the error class of a certain object, you need to use <obj_name>.valid? to refresh the errors before seeing them.
- Use <obj_name>.errors[:<attr_name>] to see the errors belonging to a certain attribute only. The <attr_name> may be replaced by base to relate the error the object as a whole.
- Use <obj_name>.errors.messages to see a hash whose values are all arrays of strings of error messages; alternatively, you can use .full_messages to get more user-friendly (with the capitalized attribute name prepended to each message strings.
- Use <obj_name>.errors.add to add a new error to a certain object.
- Use << to append a new message to the array of strings of error messages.
- Use <obj_name>.errors.clear to empty the error collection of the current object. However, even though you empty the errors collection, you still cannot save the object because <obj_name>.valid? will be run again anyway when you perform <obj_name>.save
```
class Person < ApplicationRecord
    validates :name, presence: true
end

person = Person.new
person.valid?                            # false
person.errors.full_messages[:name]       # ["Name cannot be blank."]
person.errors.clear                      # Clear all errors
person.errors.empty?                     # true
person.save                              # false
```
- Use <obj_name>.errors.clear to see how many errors associated with the current object.
## Visualize when errors happen
- Rails does not provide helpers for you to display errors. But you may want to render the form again and tell the users which kind of errors have happened.
- If you use Rails form_for helper, it will generate an extra <code><div></code> around the fields where errors happen. You may want to re-define the .css file to emphasize these fields.