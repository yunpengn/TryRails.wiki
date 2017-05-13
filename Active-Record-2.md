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
