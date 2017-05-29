- Controller is the middleman between view and model, which processes the user's request and gives response. They are usually Ruby classes inheritted from ApplicationController. Notice that to create a RESTful application, your action (method) in the controller should be the same name as the name of layouts.
- Rails does not differentiate between GET and POST parameters, both of which can be retrieved from the params hash. They may be passed by array or JSON. If it is XML, you need actionpack-xml-parser gem.
- Rails does not allow mass assignment without filtering due to security reasons. If required parameters are not provided, it will return a 400 Bad Request error.
```
class PeopleController < ApplicationController
    def update
        person = current_account.people.find(params[:id])
        person.update!(person_params)
        redirect_to person
    end

    def person_params
        params.reqiure(:person).permit(:id, :name)
    end
end
```
Notice that if you are trying to permit a non-scalar value, you need to explicitly declare it as either an array or a hash.
- Strong parameter API may often be helpful to whitelist these parameters:
```
def product_params
    params.require(:product).permit(:name, data: params[:product][:data].try(:keys))
end
```

### Session & Cookie
- Session enables you to store a small amount of data for each user temporarily. You may want to store them in 3 different ways: 1) stores everything on the client side by <code>ActionDispatch::Session::CookieStore</code>; 2) stores the data in the Rails cache by <code>ActionDispatch::Session::CacheStore</code>; 3) stores the data in the database by <code>ActionDispatch::Session::ActiveRecordStore</code> with the use of activerecord-session_store gem.<br>
No matter where the data is stored, session uses a session_id cookie to differentiate different users. For instance, user_id is often stored in the session so as to handle login/logout. You may want to do so:
```
def login
    if user = User.authenticate(params[:username], params[:password])
        session[:user_id] = user.id
        redirect_to root_url
    end
end

def logout
    @current_user = session[:user_id] = nil
    redirect_to root_url
end

private
def current_user
    @_current_user ||= session[:user_id] && User.find(session[:user_id])
end
```
- Cookies work like sessions - to store small amounts of data, however on the client side. Notice that to delete a cookie, use cookies.delete(:key).
```
class CommentsController < ApplicationController
    def new
        @comment = Comment.new(author: cookie[:commenter_name])
    end

    def create
        @comment = Comment.new(params[:comment])

        if @comment.save
            flash[:notice] = 'Thanks for your comment'
            if params[:remember_name]
                cookie[:commenter_name] = @comment.author
            else
                cookies.delete(:commenter_name)
            end

            redirect_to @comment.article
        else
            render new
        end
    end
end
```
- To render XML and JSON data, you just need the respond to format method:
```
def index
    @users = User.all
    
    respond_to |format|
        format.html
        format.xml { render xml: @users }
        format.json { render json: @users }
    end
end
```
Notice that there is no need to call <code>to_xml</code> or <code>to_json</code> as this is done implicitly.
- Filters are callback methods that runs before, around, after some controller options. Notice that filters can be inherited. A common "before" filter is login:
```
class ApplicationController < ActionController::Base
    before_action :require_login

    private
    def require_login
        unless logged_in?
            flash[:error] = "You must be logged in to access this page"
            redirect_to new_login_url
        end
    end
end
```
If you want to set customized config for some certain controller, use skip_before_action like this one:
```
class UserController < ApplicationController
    skip_before_action :require_login, only: [:new, :create]
end
```
This is reasonable because the user certainly should not be asked to log in when they try to sign up for a new account.<br>
Notice that filters can also be defined using a block or a class.
- Request forgery protection:to avoid cross-site request forgery attack, you should first make sure all actions like create, edit or destroy are achieved by non-GET request, which is within RESTful conventions already.  The second step is to add a security token for every form, which is also done automatically if you use Rails form helper.
- In every controller, for every action, we have said that it is simply a request from the client to the server + a response from the server to the client. Therefore, we get methods for us to know information about these two components.<br>
You have known that the <code>params</code> will help you get both GET and POST parameters. In fact, there are 3 additional hashes. <code>query_parameters</code> helps you get only GET parameters, while <code>request_parameters</code> helps you get only POST parameters. At last, <code>path_parameters</code> helps you get information about the url leads to that action in that controller.<br>
For the response object, a useful thing is to set custom HTTP headers:
```
response.heads["Content-type"]="application/pdf"
```
- HTTP authentication: Basic Authentication, digest Authentication
- Streaming and file download: use send_data and send_file methods. Streaming is also useful when used with action cable which basically implements what WebSocket does (because a resistant connection is established).
- Rescue: 1) Use 404 or 500 error static HTML page; 2) use rescue_from in the controller.
- If you want a specific controller to be only visited via HTTPS protocol, you can use the :force_ssl method. Alternatively, you can set config.force_ssl in the environment file.