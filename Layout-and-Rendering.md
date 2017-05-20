## Fit the pieces together
- Let's go back to MVC framework again. As we have talked so much about the active record stuff in the previous two posts, I guess you all should have a clear understanding of the "__Model__" component.
- However, you should still remember that a web appication is essentially attempting to present the information in a logical and clear way to its users. Therefore, it is significant to shown a great display to the users, which is the "__View__" component.
- Anyway, do not forget the "__Controller__" component, as it handles all the HTTP requests and provides the information from the database to the page rendering process.
- You know that we are going to talk about the view in this post, but before we start, just to clarify one thing: what is the ultimate goal of the view componnet? _To give a response to the user's request_.

### Create an HTTP response
- From the controller point of view, there are 3 ways to create an HTTP response: 1) call <code>render</code> to create a full response back to the browser; 2) call <code>redirect_to</code> to send an HTTP redirect status code; 3) call <code>head</code> to create a response consisting solely of HTTP headers.
- Corresponding to each action in a certain controller, if rendering is not explicitly called, Rails will automatically look for <code>app/view/<model_name>/<action_name>.html.erb</code> and render it.
- Notice that the extension name for all view templates are usually <code>.html.erb</code>, this calls the ActionView::TemplateHandlers class, and the standard extension is either .erb (HTML with Ruby embedded) and .builder (XML generator).
- Use <code>ActionController::Base#render</code> method can render a lot of things, like text, JSON, XML, etc. You can specify the content type of the HTTP status code. You may want to use <code>render_to_string</code> to debug.
1. To render an action view:
```
def update
    @book = Book.find(params[:id])
    if @book.update(book_update_params)
        redirect_to @book
    else
        render 'edit'
        # Or you can use => render :edit
    end
end
```
2. To render an action view from another controller:
```render 'products/new'```
3. You can even render an aribtary file (which may lead to potential security risk):
```render file: "u/app/views/ahah.html"```
4. To render pure text: use the <code>:plain</code> option, like ```render plan: "CS1101S"```.
5. To render HTML markup snippet: use the <code>:html</code> option, like ```render html: "<p>This para</p>".html_safe```.
6. To render JSON: use the <code>:json</code> option, like ```render json: @products```.
7. To render XML: use the <code>:xml</code> option, like ```render xml: @products```.
8. To render JavaScript: use the <code>:js</code> option, like ```render js: "alert('This is pop-up.');"```.

- Options for rendering: the <code>:content_type</code> option to specfiy the rendering result type, the <code>:layout</code> option to specify which layout file to use, the <code>:location</code> option to specify the HTTP location header, the <code>:status</code> option to send the HTTP status code (404, 500, 501, etc.), the <code>:format</code> option to specify which format to use (json, xml, html, etc.).
- To find the layout file: You may want to specify a layout for certain model in its controller or for the whole wensite in the application controller. See the following example:
```
class ProductsController < ApplicationController
    layout "this_product", except: [:index, :show]
end
```
- Avoid double rendering error: make sure you only can render or redirect_to once in each method. See the example:
```
def show
    @book = Book.find(params[:id])
    if @book.is_special?
        render 'special_book'
    end
    render 'book'
end
```
should be changed to
```
def show
    @book = Book.find(params[:id])
    if @book.is_special?
        render 'special_book' and return
    end
    render 'book'
end
```
- To use <code>redirect_to</code>: different from <code>render</code>, it tells the browser to send a new reuqest for a different URL. Certainly, you can also use <code>redirect_back</code> to return a page, like ```redirect_back(fallback: root_path)```. You can even use the <code>:status</code> option, like ```redirect_to photos_path, status: 301```.
- Notice the difference between <code>render</code> and <code>redirect_to</code>:
```
def index
    @books = Book.all
end

def show
    @book = Book.find(params[:id])
    if @book.nil?
        @books = Book.all
        flash.now[:alert] = "There is no such book"
        render "index"
    end
```
Notice that since we are using <code>render</code>, the index method will not executed before we render the index.html.erb, so you need to call ```@books = Book.all``` before rendering the index layout.
- Using <code>head</code> to build header-only HTTP request.

### Build a structured-well layout
- To form an overall response, you need to combine multiply parts of a layout, including but not limited to <code>asset tags</code>, <code>yield</code>, <code>content_for</code> and <code>partials</code>.
- Asset tag helpers: ```auto_discovery_link_tag, javascript_include_tag, stylesheet_link_tag, image_tag, video_tag, audio_tag```. Notice that the first three are usually put in the head section.
- <code>auto_discovery_link_tag</code>: builds HTML of RSS or Atom feeds, has options including ```:rel, :type, :title```.
- <code>javascript_include_tag</code>: to link to a script file in one of the three, ```app/assets/javascripts/, lib/assets/javascripts, vendor/assets/javascripts```. You may include one or multiply scripts one time.
- <code>stylesheet_link_tag</code>: to link to a stylesheet file in one of the three, ```app/assets/stylesheets/, lib/assets/stylesheets, vendor/assets/stylesheets```. You may include one or multiply scripts one time. Notice that you may want to override the ```:media``` and ```:rel``` options.
- <code>image_tag</code>: to link to a photo which are loaded from ```public/images```. You may want to specify additional HTML options like ```:height``` and ```:width```. And it may be good practice to specify the alternative text. Also, size, id and class options are available. See the following example:
```<%= image_tag 'this_is_int.gif', alt: 'gif photo', size: "50*20", id: 'intImage', class: 'homeImage' %>```
- <code>video_tag</code>: to link to a video (with HTML5 support) which are loaded from ```public/videos```. All HTML5 video tag options are supported: ```poster, loop, autoplay, controls, autobuffer```.
- <code>audio_tag</code>: to link to a audio (with HTML5 support) which are loaded from ```public/audios```. All HTML5 video tag options are supported: ```autoplay, controls, autobuffer```.
- Use yield and content_for: yield means the section where the view will be inserted into the layout. The main body of the view will always be inserted into a yield without name. You may want to use <code>:content_for</code> method to insert view into a named yield, which is very helpful when the desired page has distinct regions whose content should be within different files.
- Meanwhile, you can use _partials_ to render part of your page. This is accorded with the DRY (Don't Repeat Yourself) rule of Ruby on Rails. Just as its name, partials are used to render part of a page (which may be common in many pages).
- Notice that the name of a partial should start with an underscore, even though the leading underscore is ignored when you call them in the rendering statement of a view. See the following example for using partial to render a form:
```
<%= render 'shared/search_bar', search: @q do |f| %>
    <p>Name contains: <%= f.text_field :name_contains %></p>
<% end %>

<%= render 'shared/search_bar', search: @q do |f| %>
    <p>Age contains: <%= f.text_field :age_contains %></p>
<% end %>

<%= form_for(search) do |f| %>
    <h1>Search Form</h1>
    <fieldset><%= yield %></fieldset>
    <p><%= f.submit 'Search' %></p>
<% end %>
```
- Notice that a partial can have its own layout, like ```<%= render 'photo_area', layout: "guitar" %>```. Notice that the name of layouts for partials also begin with an udnerscore.
- Notice that you can pass local variables into partials by using the ```:locals``` option. Maybe we can modify the above example a bit (without the use of form helper to pass local variables):
```
<%= render partial: 'shared/search_bar', locals: { search:@name } %>

<%= render partial: 'shared/search_bar', locals: { search:@age } %>

<%= form_for(search) do |f| %>
    <h1>Search Form</h1>
    <p>Contains: <%= f.text_field :contains %></p>
    <p><%= f.submit 'Search' %></p>
<% end %>
```
- You may want to pass in local variables only in special cases. See the example below:
```
<%= render partial: 'shared/search_bar', full:true %>

<%= render partial: 'shared/search_bar' %>

<% if local_assigns[:full] %>
    <%= simple_format @body %>
<% end %>
```
- Every partial has a default local varaible with the same name as the file name of the partial. You may want to pass in it with the <code>:object</code> option. For example, you can do ```<%= render 'cat', object: @this_animal %>```.
- If you pass into a partial a collection of objects with the <code>:collection</code> option, (the singularized version of) each one of them will be rendered one by one.
```
<h1>Contacts</h1>
<p><%= render [customer1, customer2, employer1] %></p>

<p><%= customer.name %></p>

<p><%= employer.name %></p>
```
If you are afraid the collection of objects may be empty, you may do so
```<%= render partial: 'form', collection: @products || 'There are no products ready for view.' %>```
If you want to change the local varaible name of the individual object in a collection, you can
```<%= render partial: 'form', collection: @products, as: :items %>```


## Form helpers
- Form is so important that they are almost the only effective way for user input in any web application. Therfore, we put it in a seperate section.

### Start with generic forms
- A simple form-tag helper can generate forms with character set verification and security token. Notice that the security token is generated for every non-GET form. See the example below:
```
<%= form_tag do %>
    Form contents
<% end %>
```
will generate the following HTML markup:
```
<form accept-charset="UTF-8" action="/" method="post">
    <input name="utf8" type="hidden" value="&#x2713;" />
    <input name="authenticity_token" type="hidden" value="J7CBxfHalt49OSHp27hblqK20c9PgwJ108nDHX/8Cts=" />
    ... Form contents ...
</form>
```
- Let's attempt to generate a simple GET search form first:
```
<%= form_tag("search", method="GET") do %>
    <%= label_tag(:q, "Search for") %>
    <%= text_field_tag(:q) %>
    <%= submit_tag("Search") %>
<% end %>
```
which will generate the following HTML markup:
```
<form accept-charset="UTF-8" action="/search" method="get">
    <input name="utf8" type="hidden" value="&#x2713;" />
    <label for="q">Search for:</label>
    <input id="q" name="q" type="text" />
    <input name="commit" type="submit" value="Search" />
</form>
```
You may already notice that the name option (symbols) for tags in Ruby will automatically become the id and name attribute of the HTML elements. You can use this to do CSS stuff.<br>
A side note: Always use GET method for search form, as this allows the website user to bookmark their search result.
- Multiply hashes with form helper: when you specify more than 2 hashes in the form_tag helper, it may confuse the Rails routing mechanism and result in a wrong action URL, so you may need to do the following:
```form_tag({controller: "peopl", action: "search"}, method: "get", class: "simply-form")```.
- Helpers for form components: The value of these fields will be passed into the controller when the form is submitted and they are accessible via <code>params[:<field_name>]</code>. They include ```label_tag, text_field_tag, check_box_tag, radio_button_tag, text_area_tag, password_field_tag, hidden_field_tag, search_field, telephone_field, date_field, datetime_local_field, month_field, week_field, url_field, email_field, color_field, time_field, number_field, range_field```. Notice that you should always use one label along with one of the other input elements.<br>
Below are examples for everyone of them:
```
<%= text_area_tag(:message, "Hi, nice site", size: "24x6") %>
<%= password_field_tag(:password) %>
<%= hidden_field_tag(:parent_id, "5") %>
<%= search_field(:user, :name) %>
<%= telephone_field(:user, :phone) %>
<%= date_field(:user, :born_on) %>
<%= datetime_local_field(:user, :graduation_day) %>
<%= month_field(:user, :birthday_month) %>
<%= week_field(:user, :birthday_week) %>
<%= url_field(:user, :homepage) %>
<%= email_field(:user, :address) %>
<%= color_field(:user, :favorite_color) %>
<%= time_field(:task, :started_at) %>
<%= number_field(:product, :price, in: 1.0..20.0, step: 0.5) %>
<%= range_field(:product, :discount, in: 1..100) %>
```
each of which will generate an HTML input element like:
```
<textarea id="message" name="message" cols="24" rows="6">Hi, nice site</textarea>
<input id="password" name="password" type="password" />
<input id="parent_id" name="parent_id" type="hidden" value="5" />
<input id="user_name" name="user[name]" type="search" />
<input id="user_phone" name="user[phone]" type="tel" />
<input id="user_born_on" name="user[born_on]" type="date" />
<input id="user_graduation_day" name="user[graduation_day]" type="datetime-local" />
<input id="user_birthday_month" name="user[birthday_month]" type="month" />
<input id="user_birthday_week" name="user[birthday_week]" type="week" />
<input id="user_homepage" name="user[homepage]" type="url" />
<input id="user_address" name="user[address]" type="email" />
<input id="user_favorite_color" name="user[favorite_color]" type="color" value="#000000" />
<input id="task_started_at" name="task[started_at]" type="time" />
<input id="product_price" max="20.0" min="1.0" name="product[price]" step="0.5" type="number" />
<input id="product_discount" max="100" min="1" name="product[discount]" type="range" />
```

### Forms for model objects
- It is common that each form corresponds to one action of a model object in the web application. Therefore, Rails has specific helpers for forms that are tailor-made for model objects.
- Actually, you may notice in the last section that some of the form element helpers do not have the "_tag suffix. Actually, they are just what we are going to talk about in this section. They are for model object forms: the first parameter is an instance of that model object, the second parameter is a method of that model object. For example, the text field ```<%= text_field(:person, :name) %>``` will generate the HTML markup like ```<input id="person_name" name="person[name]" type="text" value="" />```.<br>
After submission of the form, the value entered by th user will be stored in <code>params[:person][:name]</code>. You may want to pass the hash <code>params[:person]</code> to <code>Person.new</code> or <code>@person</code>.<br>
You should remember to do validation after submission of the form and display the errors on the page if an, as we have discussed in the Active Record post.
- You may notice that since usually one form is for the same object, why do we need to repeat the instance name of that object for so many times (the first parameter for each field)? You are right. Rails provides <code>form_for</code> helper to bind a form to an object and all fields in that form will be about the attributes of this object. An example can be seen below:
In the app/controller/article_controller.rb, we define the new method:
```
def new
    @article = Article.new
end
```
Then, in the corresponding app/view/article/new.html.erb, we render a form:
```
<%= form_for @article, url: { action: "create" }, html: { class: "small_form" } do |f| %>
    <%= f.text_field :title %>
    <%= f.submit %>
<% end %>
```
And, the HTML markup will be created as:
```
<form accept-charset="UTF-8" action="/articles" method="post" class="nifty_form">
  <input id="article_title" name="article[title]" type="text" />
  <input name="commit" type="submit" value="Create" />
</form>
```
Notice that <code>@article</code> is the actual variable that is being modified, and the <code>form_for</code> helper yields a form builder object, which is <code>f</code> in this case. Methods (the form element tags) are called on the form builder object.
- You may want to use <codefields_for</code> helper to edit additional model objects within the same form. For example, you may do so:
```
<%= form_for @person, url: { action:"create" }, html: { class:"another_form" } do |person_f| %>
    <%= person_f.text_field :title %>
    <%= fields_for @person.contact_details do |contact_f| %>
        <%= contact_f.text_field :phone_number %>
    <% end %>
    <%= person_f.submit %>
<% end %>
```
Notice that in fact, <codefields_for</code> helper creates a similar form_builder to the one created by <code>form_for</code> helper.
- You may want to rely on record identification to simplify the use of <codeform_for</code> helper again. If you declare the article as a resource in the routes.rb, like ```resources :articles```. After that, you do not need the url option for <code>form_for</code> helper as Rails can automatically figure out its path. Notice that if you have created namespaced routes, you should use things like ```form[:admin, @article]``` instead.
- Notice that for PATCH, PUT and DELETE methods, you need to identify them as the <code>:method</code> option in the <code>form_for</code> helper.
- To generate the select menu element in a form, you may want to use things like ```<%= select_tag(:city_id, options_for_select([['Beijing', 1], ['Singapore', 2], ...])) %>.<br>
Notice that the content is in an array of many length-2 arrays (which is composed of the option text and option value). The option value will be submitted to the controller. Also notice that if not explicitly specified, the <code>:include_blank</code> is forced to be true, <code>:multiply</code> is forced to be false, <code>:size</code> is 1.
- If your select-box element is in a form associated with an active record object, you may want to do so:
```
# In the controller:
@person = Person.new(city_id: 2)

# In the view:
<%= select(:person, :city_id, [['Singapore', 1], ['Bejing, 2'], ['Harbin', 3], ...]) %>
```
Notice that you may want to specify the city_id value in the controller so that you do not need to configure for the pre-selected option in the view.<br>
If it is within a form builder object, it will look like this:
```
<%= form_for @person do |f| %>
<% ... %>
<%= f.select:city_id, [['Singapore', 1], ['Bejing, 2'], ['Harbin', 3], ...]) %>
<% end %>
```
Alternatively, you may even break the options helper into a block:
```
<%= f.select(:city_id) do %>
    <% [['Singapore', 1], ['Bejing, 2'], ['Harbin', 3], ...].each do |pair| %>
        <%= content_tag(:option, pair.first, value: pair.last) %>
    <% end %>
<% end %>
```
Notice that the name here is <code>:city_id</code> rather than <code>:city</code>.
- If all your options data are stored in a collection of arbitary objects, you may want to use ```<%= options_from_collection_for_select(City.all, :id, :name) %>```. When this is within a form associated with an active record object, you can use ```<%= f.collection_select(:city_id, City.all, :id, :name) %>```.
- To select timezone, you can use ```<% time_zone_select(:person, :time_zone) %>```.
- To select contries, you need the country_select plugin.
- Date and time form helper: If you do not want to use HTML5 date time input field, you may want to use traditional date time selecter. Notice that they are composed of several seperate elements, and the naming convention is also different: ```select_date, select_time, select_datetime``` is for non-object-related, ```date_select, time_select, datetime_select``` is for forms associated with model objects.<br>
For instance, you may want to use:
```<%= select_date Date.Today, prefix: :start_date %>```
which will yield the following HTML markup:
```
<select id="start_date_year" name="start_date[year]"> ... </select>
<select id="start_date_month" name="start_date[month]"> ... </select>
<select id="start_date_day" name="start_date[day]"> ... </select>
```
To get the actual date, you need to retrieve the input and build ```Date.civil(params[:start_date][:year].to_i, params[:start_date][:month].to_i, params[:start_date][:day].to_i)```.
- In order to upload files via a form, you need to set the form encoding to be <code>multipart/form-data</code>, which will be set automatically if you use form_for helper. However, you need to set it manually if you use for_tag helper. You may want to see the following example:
```
<%= form_tag({ action: :upload }, multipart: true) do %>
    <%= file_field_tag 'photo' %>
<% end %>

<%= form_for @person do |f| %>
    <%= f.file_upload :photo %>
<% end %>
```
Then, you can retrieve the file from either ```params[:photo]``` in the 1st case, and ```params[:person][:photo]``` in the 2nd case.<br>
Notice that the file needs to be saved after they are uploaded, the following controller code may be helpful:
```
def upload
    uploaded_io = params[:person][:photo]
    File.open(Rails.root.join('public', 'uploads', uploaded_io.original_filename), 'wb') do |fl|
        fl.write(uploaded_io.read)
    end
end
```
- You may even customize the form helper by extending the form builder object:
```
class LabellingFormBuilder < ActionView::Helpers::FormBuilder
    def text_field(attr, options={})
        label(attr) + super
    end
end

def labe;led_form_for(record, options={}, &block)
    options.merge! builder::LabellingFormBuilder
    form_for record, options, &block
end

<%= labelled_form_for @person do |f| %>
    <%= f.text_field :name %>
<% end %>
```
- Rails can handle the HTML plain POST data into meaingful hash structured data because of following naming conventions. For example, you can write the form like this:
```
<%= form_for @person do |person_form| %>
    <%= person_form.text_field :name %>
    <% @person.addresses.each do |address| %>
        <%= person_form.fields_for address, index: address.id do |address_form|%>
            <%= address_form.text_field :city %>
        <% end %>
    <% end %>
<% end %>
```
which will yield the following HTML markup:
```
<form accept-charset="UTF-8" action="/people/1" class="edit_person" id="edit_person_1" method="post">
    <input id="person_name" name="person[name]" type="text" />
    <input id="person_address_23_city" name="person[address][23][city]" type="text" />
    <input id="person_address_45_city" name="person[address][45][city]" type="text" />
</form>
```
- If your form needs to be submitted to an external source, you may want to do so:
```
<%= form_for @invoice, url: 'https://www.paygate.com/', authenticity_token: '12312ckjfaklvjavaasklfjklvnalk' do |f| %>
    ... <Form Content> ...
<% end %>
```
- You can also allow nested attributes. For example, if you think one person can have multiply addresses, you may want to do so:
```
class Person < ApplicationRecord
    has_many :addressed
    accepts_nested_attributes_for :addressed, allow_destroy: true, reject_if: lambda { |attr| attr['kind'].blank? }
end

def create
    @person = Person.new(person_params)
end

def person_params
    params.require(:person).permit(:name, addresses_attributes: [:id, :kind, :street, :_destroy])
end

# To let the user add addresses
<%= form_for @person do |f| %>
    Addresses:
    <ul>
        <%= f.fields_for :addresses do |fm| %>
            <li>
                <%= fm.label :kind %>
                <%= fm.text_field :kind %>
                <%= fm.label :street %>
                <%= fm.text_field :street %>
            </li>
        <% end %>
    </ul>
<% end %>

# To let the user delete addresses
<%= form_for @person do |f| %>
    Addresses:
    <ul>
        <%= f.fields_for :addresses do |fm| %>
            <li>
                <%= fm.check_box :_destroy %>
                <%= fm.label :kind %>
                <%= fm.text_field :kind %>
            </li>
        <% end %>
    </ul>
<% end %>
```