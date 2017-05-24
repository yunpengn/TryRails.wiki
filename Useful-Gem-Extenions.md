## Squeel
- GitHub Repository: Click [here](https://github.com/activerecord-hackery/squeel)
- Documentation: Click [here](http://www.rubydoc.info/gems/squeel/1.2.3)

### Squeel Query DSL
- DSL stands for Domain-Specific Language. Squeel uses it to let Activerecord receive blocks. Therefore, this means the magic of Squeel is inside the curly braces {}. Stubs and keypaths are two kinds of Squeel blocks. In fact, Squeel works because of using Ruby's <code>instance_eval</code>.
- Notice that instance methods or variables inside the block will not refer to those of the outer object. If you really need them, assign them locally before the block. Alternatively, you can use my{<name>} to call them.
- Stubs are similar to the normal :where condition, for example:
```
Person.where{{name => 'Andle'}}
```
Notice there are double curly braces, the first of which starts the blocks, the second of which starts the hash.
- Keypaths are usually used to solve the problem with deeply nested hash. For example, in normal Active Record, you may want to write ```Person.joins(:articles, {:comments => :person})```. With keypaths, you can write in the following way: ```Person.joins{articles.comments.person}```.
- All of the Arel predicates can be used within a Squeel DSL block. That's the reason why Arel is called a framework framework. For example, we want to generate this query:
```
SELECT "people".* FROM "people" WHERE "people"."name" = "Joe"
```
which can be done in each of the following forms:
```
Person.where(:name => "Joe")
Person.where{{name => "Joe"}}
Person.where{{name.eq => "Joe"}}
Person.where{name.eq "Joe"}
Person.where{name == "Joe"}
```
Let's see another more complicated example,
```
SELECT "people".* FROM "people"
WHERE ("people"."name" LIKE 'Ernie%' AND "people"."salary" < 5000) OR
       "people"."name" LIKE 'Jim%' AND "people"."salary" < 10000)
```
which can be done in standard Active Record like this:
```
Person.where("(name LIKE ? AND salary < ?) OR (name LIKE ? AND salary < ?)",
             'Ernie%', 5000, 'Jim%', 10000)
```
However, with Squeel DSL, you can do this simply:
```
Person.where{((name =~ 'Ernie%') & (salary < 5000)) | ((name =~ 'Jim%') & (salary < 10000))}
```
- In squeel, you are allowed to create custom alias, like this:
```
Squeel.configure do |cfg|
    cfg.alias_predicate :is_less_than, :lt
end
```
After doing this configuration, instead of doing
```
Person.where{salary.lt 5000}
```
you may also be able to write
```
Person.where{salary.is_less_than 5000}
```
- Compound conditions in Squeel:<br>
Maybe, one day you need to do so
```
names = ['Joe%', 'Zhe%', 'Li%']
Person.where('name LIKE ? OR name LIKE ? or name LIKE ?', *names)
```
However, what if you do not know the size of the array at first? A quick fix is like this:
```
Person.where((['name LIKE ?'] * names.size).joins(' OR '), *names)
```
With Squeel DSL, you can do this much simpler:
```
Person.where(name.like_any names)
```
- Sifter: used to make generic scopes (to make your life happier).<br>
For example, you may want to create the following scope (or method, anyway they are equivalent):
```
def self.title_or_body_contains(str)
    where{title.matches("%#{str}%") | body.matches("%#{str}%")}
end
```
Notice that the power of Squeel DSL has been applied here. But we can do one step further:
```
class Article < ActiveRecord::Base
    sifter: title_or_body_contains |str|
        title.matches("%#{str}%") | body.matches("%#{str}%")
    end
end
```
Then, you can write alternatively that:
```
Article.where{sift :title_or_body_contains, 'awesome'}
```
Or, it can be more complicated like:
```
Person.joins(:article).where{ {article => sift(:title_or_body_contains, 'awesome')} 
```
Notice that, you can also modify the scope before like this:
```
def self.title_or_body_contains(str)
    squeel{title.matches("%#{str}%") | body.matches("%#{str}%")}
end
```
- Subqueries: an ActiveRecord::Relation value can be used as the input for a predicate so as to create nested queries. For example:
```
awesome_people = Person.where{awesome = true}
Article.where{author_id.in(aweesome_people.select{id})}
```
- <code>joins</code>: Squeel DSL has added a few enhancements for <code>joins</code>. Keypaths can be used within <code>joins</code> clause, and inner/outer <code>joins</code> can be specified.
```
Person.joins{articles.outer}
Note.joins{notable(Person).inner}
Comment.joins{notable(Person).articles}
```
More usefully, you can refer to these names (especially when you try to make self-joins associations):
```
Person.joins{children.parent.children}.
       where{(children.name.like 'Erbie%') |
             (children.parent.name.like 'Ernie%') |
             (children.parent.children.name.like 'Ercie%')}
```
- <code>includes</code>: use outer joins defaultly, and be used be with references
```
# Without Squeel DSL
Person.includes(:articles => {:comments => :person}).references(:all)
# With Squeel DSL
Person.includes{articles.comments.person}.reference(:all)
```
Notice it may be a bit different if you are using versions older than Rails 4.x
- You can also insert SQL functions easily:
```
person = Person.select{
    coalesce(name, '<no name given>').ass(name_with_default)
}.first
person.name_with_default
```
When you use stub, symbol inside, notice the scope will be relative unless ~ is used.
```
Person.joins{articles}.group{articles.title}.having{{articles => {max(id) => id}}}
Person.joins{articles}.group{articles.title}.having{{articles => {max(~id) => id}}}
```

## Simple Form
- GitHub Repository: Click [here](https://github.com/plataformatec/simple_form)
- Documentation: Click [here](http://www.rubydoc.info/github/plataformatec/simple_form/master/frames)

### Basic usage
- Simple form does not intend to change the way of Rails official form helper. It just uses DSL to enhance the formatting and reduce repeated work.
- To start with, create a simple form using <code>simple_form_for</code>:
```
<%= simple_form_for @user do |f| %>
    <%= f.input :username %>
    <%= f.input :password %>
    <%= f.button :submit %>
<% end %>
```
Notice that, by default, you just need the column name in the database table, then simple form will create the label, hint, error message and placeholder for you.
- Certainly, you are allowed to customize the behaviours:
```
<%= simple_form_for @user do |f| %>
    <%= f.input :username, label: 'Your name please', error: 'Name is mandatory field' %>
    <%= f.input :password, placeholder: 'type your password', hint: 'no special character', label: false %>
    <%= f.button :submit %>
<% end %>
```
- You can easily change the value of any HTML attribute:
```
<%= simple_form_for @user do |f| %>
    <%= f.input :username, label_html: { value: '1' } %>
    <%= f.input :password, hint_html: { id: 'my_id' } %>
    <%= f.button :submit, input_html: { class: 'special' } %>
<% end %>
```
In case that you want to overwrite the default HTML attributes for all fields in one form:
```
<%= simple_form_for @user, defaults: { input_html: { class: 'my_class' }} do |f| %>
    <%= f.input :username %>
    <%= f.input :password %>
    <%= f.button :submit %>
<% end %>
```
- Notice that, all fields are required in simple form. However, if presence is specified in the model, simple form will differentiate required and optional fields. Required fields have a label prefixed with an asterisk *. You may overwrite the required behaviour in the layout as well:
```
<%= simple_form_for @user do |f| %>
    <%= f.input :username, required: false %>
    <%= f.input :password %>
    <%= f.button :submit %>
<% end %>
```
- By default, simple form uses the data type in the database table to determine the input field type. For example, both text and string columns have a text input field. A boolean column has a checkbox. However, you may change this:
<%= simple_form_for @user do |f| %>
    <%= f.input :username %>
    <%= f.input :password %>
    <%= f.input :description, as: :text_area %>
    <%= f.input :accepts, as: :radio_buttons %>
    <%= f.button :submit %>
<% end %>
- simple form accepts all options in the Rails official form helper.
- If you use input_field rather than input, then the field will not be wrapped around with a div.
- The :collection option may be used to create a select field, see the example below:
```
<%= simple_form_for @user do |f| %>
    <%= f.input :user %>
    <%= f.input :age, collection: 18..60, selected: 21 %>
    <%= f.button :submit %>
<% end %>
```
- For timezone and country select, you can use the :priority option:
```
f.input :resident_country, priority: ['Brazil']
f.input :time_zone, priority: /US/
```
When using country_select, you can restrict to a few countries by the :collection option
```
f.input :target_country, priority: ['Singapore'], collection: ['Singapore', 'US', 'China', 'Russia']
```
- Simple form has enhanced enough so that it is easy for making forms for associated objects. If we have the following relations:
```
class User < ApplicationRecord
    belongs_to :company
    has_and_belongs_to_many :roles
end

class Company < ApplicationRecord
    has_many :users
end

class Role < ApplicationRecord
    has_and_belongs_to_many :users
end
```
Then, we can create a form easily:
```
<%= simple_form_for @user do |f| %>
    <%= f.input :name %>
    <%= f.association :company %>
    <%= f.association :roles %>
<% end %>
```
Easily, you create a select field for company, and a select field with :multiple option to select roles. If you want to use radio-buttons and check-boxes instead, you can choose the one below:
```
<%= simple_form_for @user do |f| %>
    <%= f.input :name %>
    <%= f.association :company, as: :radio_buttons %>
    <%= f.association :roles, as: :check_boxes %>
<% end %>
```
Notice that we already have fields for associated objects, why don't we just take one step further and maybe let us use Squeel DSL here.
```
<%= simple_form_for @user do |f| %>
    <%= f.input :name %>
    <%= f.association :company, collection: Company.active.order(:name), prompt: 'Choose a company' %>
    <%= f.association :roles, label_method: :role_name, value_method: :role_id, include_blank: false %>
<% end %>
```
Although we can do a lot of things with association helper, please be caution that it has only been tested with standard Rails Active Record. Therefore, try not to use other DSL enhancements with it.
- Buttons: we have used the button helper to create the submit button in our first example. However, more options are available.
```
<%= f.button :submit, 'Button Text Put Here', class: 'my-button' %>
```
It can also accept a block, so you can also do so:
```
<%= f.button :submit do %>
    Custom Text Appearing on the Button
<% end %>
```
- You can use simple form in another way: still adapt Rails default form helper, and then wrap simple form in a block following it.
```
<%= f.input :name do %>
    <%= f.select :name, Name.all.map { |r| [r.name, r.id, {class: r.company.id}] }, include_blank: true %>
<% end %>
```

### Extra helper for Rails form_for
- As long as you use this simple form gem in the Rails app, it will add a few methods to your default Rails form_for helper as well. That means, you can still enjoy the benefits of simple form even without building the whole form with it.
- simple_field_for: use simple form gem for one single field rather than the whole form.
```
<%= form_for @users do |f| %>
    <%= f.simple_fields_for :posts do |fm| %>
        fm.input :title
        fm.input :body, as: :text_area
    <% end %> 
<% end %>
```
- collection_radio_butto: the same API as collection_select
```
<%= form_for @user do |f| %>
    <%= f.collection_radio_buttons :options, [[true, 'Yes'], [false, 'No']], :first, :last %>
<% end %>
```
Similarly, you can also do collection_checkbox:
```
<%= form_for @user do |f| %>
    <%= f.collection_check_boxes :options, [[true, 'Yes'], [false, 'No']], :first, :last %>
<% end %>
```
You can even use it with association helper:
```
<%= form_for @user do |f| %>
    <%= f.collection_check_boxes :role_ids, Role.all, :id, :name %>
<% end %>
```
