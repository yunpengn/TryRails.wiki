## Active Record Callbacks
### Introduction
- Why do we want to learn "Active Record Callbacks"?
- Because we want to learn the whole life cycle of the active record of an object (or the class it belongs to).
- Because we want to accompany some actions with some events.
- Callbacks enable you to trigger some event before / after an active record object is creted / updated / shown / destroyed.

### What is callback
- Callbacks means whenever before / after a certain method is called, another method will be triggered.
- To use callbacks in active record objects, you need to register them in a macro-styled way (usually written in the models).
- It is good parctice to set callback methods to be private.
- Below is an example:
```
class User < ApplicationRecord
    validates :username, :email, presence: true
    before_validation :ensure_username_is_filled, on: :create

    private
    def ensure_username_is_filled
        if username.is_nil?
            username = email
        end
    end
end
```
- Callback can also be a block. Consider using this when your callback event is so short to fit into one line.
```
class User < ApplicationRecord
    validates :username, :email, presence: true
    
    after_create do
        if username.blank?
            username = email
        end
    end
end
```

### Available callbacks
- For <code>create</code> an object, please use: ```before_validation, after_validation, before_save, around_save, after_save, before_create, around_create, after_create, after_commit, after_rollback```.
- For <code>update</code> an object, please use: ```before_validation, after_validation, before_save, around_save, after_save, before_create, around_create, after_create, after_commit, after_rollback```.
- For <code>destroy</code> an object, please use: ```before_destroy, around_destroy, after_destroy, after_commit, after_rollback```.
- For other actions, you may want to use: ```after_initialize, after_find```.
- See the following example:
```
class Student < ApplicationRecord
    after_initialize do |user|
        puts "You have just used some disk space."
    end
end

>> User.new
=> You have just used some disk space.
>> User.find(params[:id])
=> You have just used some disk space.
>> User.last
=> You have just used some disk space.
```
- Addtionally, you may want to use ```after_touch```.
- See the following example:
```
class Student < ApplicationRecord
    belongs_to : school
    after_touch do |stu|
        puts "#{stu.name} has just been touched."
    end
end

class School < ApplicationRecord
    has_many :students
    after_touch do |sch|
        puts "#{sch.name} has just been touched."
    end
end

>> @last_stu = Student.last
>> @last_stu.touch
=> NUS has just been touched.
=> Hailin has just been touched.
=> true
```

### Let it go - run / skip the callbacks
- The following actions may trigger callbacks:```create, create!, destroy, destroy!, destroy_all, save, save!, save (validate: false), toggle!, update_attribute, update, update!, valid?```.
- <code>after_find</code> is trigger by these actions: ```all, first, last, find_by, find_by_*, find_by_*!, find_by_sql```.
- The following actions may skip callbacks: ```decrement, decrement_counter, delete, delete_all, increment, increment_counter, toggle, touch, update_column, update_columns, update_all, update_counters```. However, you generally should not use them because there may exist important business logic in the callback methods.
- Callbacks are relational, meaning that any association between active record objects will be reflected on their callback. See the following examples:
```
class User < ApplicationRecord
    has_many :articles, dependent: :destroy
end

class Article < ApplicationRecord
    belongs_to :user, dependent: :destroy
    
    after_destroy do |art|
        puts "An article has just been destroyed."
    end
end

>> user = User.first
>> user.articles.create!
>> user.destroy
=> An article has just been destroyed.
```
- You can also use :if, :unless to do conditional callbacks.
- You can write callback registration and the the callback method body in a class so that it can be reused. It is up to you to declare the callback method to be either instance method or class method. In the same class, you can declare multiply callback methods.

### Transcation callback
When your app interacts with external database system, you may want to check whether the database action is completed, therefore, <code>after_commit</code> and <code>after_rollback</code> may be useful.


## Active Record Association
- Active Record association is acutally the inheritance between different classes in the application layer and the foreign key connection in the database layer.
- There are 6 types of association: ```belongs_to, has_one, has_many, has_one :through, has_many :through, has_and_belongs_to_many```.
- Notice that associations are implemented using macro-style calls, therefore, you declare them in the models and many helpers will be available.

### A brief understanding of every type of associations
- <code>belongs_to</code> is a one-to-one relation between two active record objects. If A belongs to B, that means each A belongs to one and only one __unique__ B. Notice that since this relation is one-to-one, the name of the object should be in singular form. In fact, in the database of A, it stores the id of B as a foreign key. For example,
```
class Book < ApplicationRecord
    belongs_to :author
end
```
- <code>has_one</code> is a one-to-one relation as well. However, it has a different meaning from <code>belongs_to</code>. If A has one B, that means A can possess at most one B. Yes, you may notice that Rails is so simple that the meaning of the code is literally the English meaning. So, why is Rails hard to learn? You should not think so now (since you have already been reading this guide to Rails, not other guides). In face, the difference exists in the database schema. If A has one B, then B's database stores the id of A as a foreign key. <code>belongs_to</code> has a converse process.
- <code>has_many</code> is a one-to-many relation. You will often find this on the other side of a <code>belongs_to</code> association. If A has many B, then in each row of B's database, there is another column of A's id. Since it is one-to-many, the name of the model B should be pluralized.
- <code>has_many :through</code> is a many-to-many relation. The assocation means that model A and model B can have many connection, however, each connection will set up a unique object of model C. In the database level, the table of A and B do not store any foreign keys. However, in the table of C, it stores both the id of A and B. You can analogy this as a twice-partition graph. On the left, there is a group of As; on the right, there is a group of Bs. And C are all the lines connecting between the left side and the right side. See the following example:
```
class Doctor < ApplicationRecord
    has_many :appointments
    has_many :patients, through: :appointments
end

class Patient < ApplicationRecord
    has_many :appointments
    has_many :doctors, through: appointments
end

class Appointment < ApplicationRecord
    belongs_to :doctor
    belongs_to :patient
```
There is another important use of <code>has_many :through</code>, which is to create short-cuts.
```
class Article < ApplicationRecord
    has_many :sections
    has_many :paragraphs, through: :sections
end

class Section < ApplicationRecord
    belongs_to :article
    has_many :paragraphs
end

class Paragraph < ApplicationRecord
    belongs_to :section
end
```
This kind of shortcuts enables you to do things like ```@article.paragraphs``` easily.
- <code>has_one :through</code> is a one-to-one relation, however, through a mid-client (like those real esate agencies, maybe?) So you may wonder why do we need this agent? That's because 1) it is more like the real world if we do that; 2) we can make shortcut to visit from A to B and also from A to C directly. See the following example:
```
class Customer < ApplicationRecord
    has_one :account
    has_one :account_history, through: account
end

class Account < ApplicationRecord
    belongs_to :customer
    has_one :account_history
end

class Account_history < ApplicationRecord
    belongs_to :account
end
```
- <code>has_and_belongs_to_many</code> creates a many_to_many relation directly. Different from <code>has_many :through</code>, this relation was created directly (without the help of a mid-agent). But anyway, you should know that in the database layer, if model A and model B is connected in this way, then there must exist another table called <A_name>_<B_name>. Otherwise, it cannot be implemented, right! Altough Rails has so many magics, there should be underlyin principles, right!
- polymorphic association (_CAUTION: advance topic_)<br>
```
class Photo < ApplicationRecord
    belongs_to :imagable, polymorphic: true
end

class Employee < ApplicationRecord
    has_many :photos, as: :imagable
end

class Customer < ApplicationRecord
    has_many :photos, as: :imagable
end
```
How to use it: you can do 3 kinds of transformation by 1) ```@employee.photos```; 2) ```@customer.photos```; 3) ```@picture.imagable```.<br>
How does this happen: there are two columns of foreign keys in the table of ```photos```, which is ```imagable_id``` and ```imagable_type``` respectively.
- More crazily, you can even have <code>self_joins</code>. That means, there may exist some relation between the objects of the same model. See the following example:
```
class Employee < ApplicationRecord
    has_many :sub_ordinates, class_name: 'Employee', foreign_key: 'manager_id'
    belongs_to :manager, class_name: 'Employee'
end
```
Therefore, this enables you to do things like ```@employee.sub_ordinates``` and ```@employee.manager``` both. In the actual database table, there is only one addtional column, which is ```manager_id```.

### Pro Tips
1. control cache by <code>reload</code>.
2. avoid using reserved words.
3. update the schema (<code>belongs_to</code> and <code>has_and_belongs_to_many</code>).
4. control the scope of association. See the following example:
```
module TryRails
    module Bill
        class Business < ApplicationRecord
            has_one :deal, class_name: "TryRails::Account::Deal"
        end
    end

    module Account
        class Deal < ApplicationRecord
            belongs_to :business, class_name: "TryRails::Bill:Business"
        and
    end
end
```
5. Use bi-directional association when appropriate. Although Rails is smart enough to automatically update all associated information spread in different tables as long as one of them changed. However, there will not be automatic update if these options are used: ```:condtions, :through, :class_name, :polymorphic, :foreign_key```. In such cases, you may want to use ```:inverse_of``` to explicitly declare the bi-directional association, however, this does not work with ```:through, :polymorphic, :as``` associations.
6. Assoication callback: they are addtional callback methods, which may be triggered in 4 ways: ```before_add, after_add, before_remove, after_remove```. See the following example:
```
class Customer < ApplicationRecord
    has_many :products, before_add: :check_credit_limit

    def check_credit_limit
        ...
    end
```
7. Association extension: use anonymous modules or named module. See the following example:
```
module FindRecentExtension
    def find_recent
        where("created_at > ?", 5.days.ago)
    end
end

class Author < ApplicationRecord
    has_many :books, -> { extending FindRecentExtension }
end

class User < ApplicationRecord
    has_many :accounts, -> { extending FindRecentExtension }
end
```
8. Single Table Inheritance (STI): store different models in one table by adding a column called ```type: string```. For example, we want to store cars, bicycles, autocycles in a table called ```vehicles```. Then, we will first run ```rails generate model vehicle type:string color:string price:decimal{10.2}```. After that, we just let the 3 models inherit from ```vehicles``` table. For example, use ```rails generate model car --parent=Vehicle``` to generate the cars. Its controller will then look like this:
```
class Car < Vehicle
end
```
Therefore, all methods and behaviours of vehicles will be available to cars. We may want to create an object of a ```car``` by using ```Car.create(color: "red", price: 2890)```. This is equivalent to the SQL query statement like ```INSERT INTO Vehicles (type, color, price) VALUES ("car", "red", 2890)```.


## Active Record Query Interface
To begin with, let me tell you that the following examples will be illustrated using these three active record objects:
```
class Client < ApplicationRecord
    has_one :address
    has_many :orders
    has_and_belongs_to_many :roles
end

class Address < ApplicationRecord
    belongs_to :client
end

class Order < ApplicationRecord
    belongs_to :clienet, counter_cache: true
end

class Role < ApplicationRecord
    has_and_belongs_to_many :clients
end
```
### To retrieve objects from the database
- First, take note of the data type: If the finder method returns a collection, then it will be an instance of ```ActiveRecord::Relation```; if it is a single entry, then it will be simply an instance of the target active record object.
- Among all of these operations, ```Model.find(options)``` is the most primary one. It will convert the supplied options into an SQL query statement, retrieve the query result into corresponding Rails objects, and run ```after_find``` and ```after_instantiate``` callback methods.
- <code>find(<obj_id_no>)</code> will retrieve the object whose primary key (the id column) is provided. If not found, it will raise an ```ActiveRecord::RecordNotFound``` exception. See the following examples:
```
client = Client.find(10)
two_clients = Client.find(1, 7)
three_clients = Client.find([1, 5, 9])
many_clients = Client.find((1..7))
```
- <code>take</code> and <code>take!</code>: without any explicit ordering, return a certain number of rows in the database. For example, ```Client.take``` usually returns the first (without any guarantee) row in the ```clients``` table. Also,  ```Client.take (3)``` is equivalent to the SQL query statement ```SELECT * FROM clients LIMIT 3```.<br>
You may wonder, why there is no guarantee for which row will be returned? Because it depends on the database engine.
- <code>first</code> and <code>last</code>: returns the first / last row according to the natural ordering of the primary key. If no record is found, it will simply return ```nil``` (no exception will be raised). If supplied with a numerical parameter, it will return the first / last ```n``` rows in the certain table.<br>
Certainly, if you do not want to order them by the primary key, you can use things like ```client = Client.order(:first_name).first(2)```.<br>
You are also free to use <code>first!</code> and <code>last!</code>, which will raise an ```ActiveRecord::RecordNotFound``` exception when no record is found.
- <code>find_by</code> will return the first record which satisfy the given constraints, which is equivalent to ```where(...).take```. You may want to raise an exception if you use <code>find_by!</code>.

### What if there are too many rows - retrieve them in batches
- When the database is too large, it is impractical to do things like ```Client.all.each```. You should consider <code>find_each</code> and <code>find_in_batches</code> instead. 
- <code>find_each</code>: retrieve the users by batches and fetch them into the module. See the example:
```
User.find_each do |usr|
    Newsletter.weekly(usr).deliver_now
end
```
Notice that there are options for <code>find_each</code> like ```:batch_size, :start, :finish, :error_on_ignore```. See the following example:
```
User.find_each(start: 2000, finish: 10000) do |usr|
    Newsletter.weekly(usr).deliver_now
end
```
- <code>find_in_batches</code>: do the similar thing as <code>find_each</code>, however, records are yielded to the block as an array of all objects in one batch (instead of individually).
```
Invoice.find_in_batches do |invoices|
    export.add_invoices(invoices)
```

### Conditional Query
- Use pure strings (which may lead to SQL injection attack), like ```Client.where("orders_count = 2")```.
- Replacement (format output): like ```Client.where("orders_count = ? AND locked = ?", params[:orders], true).<br>
Notice that ```Client.where("orders_count = ?", params[:orders])``` is much more secured than ```Client.where("orders_count = #{params[:orders]}")``` because of argument safety. This looks like prepared statements in PHP.<br>
Placeholders are also allowed: Change the above code a little bit into ```Client.where("orders_count = :orders AND start_date = :start", {start: today, orders: params[:orders]}).
- Use hash conditions: use the field name directly like ```Client.where(locked: true)``` and ```Client.where('locked' => true)```. This can even be used on associated models. For example, if we want to associate all the articles written by one person, we may want to do ```Author.joins(:articles).where(articles: { author: :author })```.<br>
- Use not.
- Use select and distinct: To get all names without duplicate, use ```Client.select(:name).distinct```.
- Use limit and offset: return 31st to 35th user in the table, use ```Client.limit(5).offset(30)```.
- Use group: like ```Order.select("date(created_at) as ordered_date, sum(price) as total_price").group("date(created_at)")```.<br>
To get the count of each group, use ```Order.group(:payment_status).count```.
- Use having to specify conditions on the group statment, so do things like ```Order.select("date(created_at) as ordered_date, sum(price) as total_price").group("date(created_at)").having("sum(price) > ?", 120)```.
- You may want to override some existing conditions (like what I do to select "soft-deleted" objects when the gem Pranoid is used), in the following ways:
1. Remove some constraints by <code>unscope</code>: ```Article.where('id < 10').limit(20).order('id desc').unscope(:order)```. Another example is ```Article.where('id < 10 AND trashed = false').limit(10).unscope(where: :id)```.
2. Override conditions by by <code>only</code>: ```Article.where('id > 10').limit(20).order('id desc').only(:where, :order)```.
3. If an active record has default (used-customd) order, you need <code>reorder</code> to overwrite it. For example:
```
class Article < ApplicationRecord
    # Note this means comments are ordered by posted, not articles.
    has_many :comments, -> {order('posted at DESC')}
end

Article.find(15).comments.reorder('name asc')
```
4. Use <code>reverse-order</code> to reverse the original ordering.
5. Use <code>rewhere</code> to override the existing where clause.
- Use <code>none</code> to represent an empty return value, like ```Client.none```.
- Use <code>readonly</code> to make the returned object(s) read-only. If you try to modify it, it will raise a ActiveRecord::ReadOnlyRecord exception.
- Locking record in active record: because multiply users may access the same record concurrrently, you may need to lock some of the processes. This can be done in two ways:
1. Optimistic locking: keep a column called lock_verion (int), increment by 1 each time the row is updated. When an update request is received, it will check whether the lock_version is lower than the current version, if so, it will raise an ```ActiveRecord::StableObjectError``` exception.
2. Pessimistic locking: Use the locking mechanism from the underlying database.

### Eager loading
- N + 1 query problem: buggy code segments which cause two many query requests to the database servers. For example:
```
clients = Client.limit(10)

clients.each do |cli|
    puts cli.address.postcode
end
```
The problem is that N + 1 queries have been executed: 1 (to find 10 clients) + 10 (to retrieve from the database again to find the postcode of the address, because you need to go to address table to load each of them).<br>
To solve this problem, we just need the includes method. See the new code:
```
clients = Client.includes(:address).limit(10)

clients.each do |cli|
    puts cli.address.postcode
end
```
This code will just execute 2 queries, rather than 11 queries.<br>
The equivalent SQL query statement is ```SELECT * FROM clients LIMIT 10; SELECT addresses.* FROM addresses WHERE (addresses.client_id IN (1,2,3,4,5,6,7,8,9,10));```.
- N + 1 problem with multiply queries: Either use array ```Articles.includes(:category, :comments)``` or use nested hash ```Category.includes(articles: [{comments: :guests}, :tags]).find(1)```.
- You can use where to specify conditions for eager loading, but you are recommended to use joins instead.

### Scope
- Scoping means that you can abstract some commonly-used queries and just call (or reference to) them like additional methods. All these scoping will return an ActiveRecord::Relation object, so we can further query on them.
- To understand scoping better, see the following example:
```
class Article < ApplicationRecord
    scope :published, -> { where(is_published: true) }
end
```
This is equivalent to
```
class Article < ApplicationRecord
    def self.published
        where(is_published: true)
    end
end
```
To choose which one to use is just personal perferrence.
- Scopings are also chainable, see the example:
```
class Article < ApplicationRecord
    scope :published, -> { where(is_published: true) }
    scope :published_and_commented, -> { published.where('comment_count > 0') }
end
```
- Just as normal method, scoping also can have parameters:
```
class Article < ApplicationRecord
    scope :published_before, ->(time) { where('published_at < ?', time) }
end
```
- Scoping can also have conditionals, see the example:
```
class Article < ApplicationRecord
    scope :published_before, ->(time) { where('published_at < ?', time) if time.present? }
end
```
However, notice that a scope will always return an ActiveRecord::Relation object even if the conditional evaluates to false (in which case a class method will return nil). This may cause NoMethodError when chaining with class methods.
- Use default scope if you wish one scope to be applied through all queries on an active record object.
```
class Client < ApplicationRecord
    default_scope { where('removed_at IS NULL') }
end
```
Notice that ```default_scope``` is applied as well when creating/building a record, but not while updating a record.<br>
Also note that ```default_scope``` is __prepanded__ before all scope and where conditions.
- Merging of scopes: You can use ```AND``` to merge two where clauses, this can also be done with scopes.
```
class Article < ApplicationRecord
    scope :active, -> { is_active: true }
    scope :has_comments, -> { 'comment_count > 0' }
end

# If we want to use both scopes together, just do
Article.active.has_comments
```
- You can use the ```unscoped``` method to remove all scopings. This is especially useful when you want to remove the defauly scope.
- Dynamic finders: ActiveRecord provides some prebuilt shortcuts for you to use. For example, if you have a column called customer_name, then you can use the finder find_by_customer_finder for free. Looks like DOM, isn't it?<br>
If you use find_by_<column_name>!, then it may raise an ActiveRecord::RecordNotFound error.<br>
If you want to use multiply columns, just use things like ```find_by_name_and_age(:name, :age)```.
- You can also use ```enum``` variables, which may help you get some additional scopings for free.
```
class Book < ApplicationRecord
    enum availability: [:available, :unavailable]
end

@books = Book.available
@books.first.unavailable?
```

### Active Record Method Chaining
- Method chaining enables us to use multiply active record query interfaces in a straightforward way. As long as the previous method returns an ```ActiveRecord::Relation```, like ```all, where``` and ```joins``` objects. However, if the return value is a single object, it has to be at the end of the statement.<br>
Notice that Rails uses lazy loading, meaning that when an active record method is called, the query to the database will not be executed until the value is indeed needed.
- It is a common practice that you try to find a record or create one if it does not exist. You can do so by using <code>find_or_create_by</code> and <code>find_or_create_by!</code> methods.<br>
However, you should know that if we create a new record if it does not exist, the new one may not be saved if it fails the validations.<br>
<code>find_or_initialize_by</code> works in a similar way, but it calls <code>new</code> instead of <code>createcode>, which means the new model instance is stored in the memory but not to the database.
- You may want to use <code>find_by_sql</code> if you want to use SQL query statement by yourself. Notice that this method will return an array of object even if there is only one row.<br>
Another similar method is <code>.connection.select_all</code>, which will return an array of hash but will not instantiate them. See the following example:
```
Clinets.connection.select_all("SELECT first_name, created_at FROM clients WHERE id = 1")

# => [{"Li Lei", "2017-05-04 12:34:56"}]
```
Another method <code>pluck</code> just helps you to select one or a few columns, like <code>Clients.where(is_active: true).pluck(:first_name, :created_at)</code><br>
Notice that <code>pluck</code> (unlike <code>select</code>) does not create active record objects, it directly builds an Ruby built-in array, which may result in better performance when the records are big.<br>
However, this may become a sad thing, because no active record objects means you cannot do method chaining anymore. Thus, <code>pluck</code> has to be put at the end of the statement.
- <code>ids</code> help you quickly pick up the priamry keys of active record objects.
- <code>exist?</code>, <code>any?</code>, <code>many?</code> returns a boolean value and can be used to check whether a model or relation exists.
- <code>:count</code> can be used to calculate the number of rows in an active record model or relation. If a column represents a numerical, you can even use <code>average</code>, <code>minimum</code>, <code>maximum</code> and <code>sum</code>.
- <code>:explain</code> can be used to prettily print an emulation how the query is being executed.