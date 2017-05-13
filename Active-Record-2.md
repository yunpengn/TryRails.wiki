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
