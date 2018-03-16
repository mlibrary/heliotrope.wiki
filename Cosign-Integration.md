```
./app/controllers/application_controllers.rb
  # Behavior for devise.  Use remote user field in http header for auth.
  include Behaviors::HttpHeaderAuthenticatableBehavior

./app/models/user.rb
  # Use the http header as auth.  This app will be behind a reverse proxy
  #   that will take care of the authentication.
  Devise.add_module(:http_header_authenticatable,
                    strategy: true,
                    controller: :sessions,
                    model: 'devise/models/http_header_authenticatable')

  # Add our custom module to devise.
  devise :http_header_authenticatable

./config/application.rb
  # Add lib directory to autoload paths
  config.autoload_paths << "#{config.root}/lib"
  config.autoload_paths << "#{config.root}/lib/devise"

  # URL for logging the user out of Cosign
  config.cosign_logout_url = Settings.cosign_logout_url

./config/routes.rb
  devise_for :users, path: '', path_names: { sign_in: 'login', sign_out: 'logout' }, controllers: { sessions: 'sessions' }, skip: %i[registration password]
  get 'logoff', controller: :sessions, action: :terminate, as: :terminate_user_session

./config/environments/development.rb
  # Middleware to fake authentication header field that would come from apache.
  # See comments in ./lib/devise/fake_auth_header.rb for more details.
  config.middleware.use FakeAuthHeader

./config/settings/development.yml
  # cosign_logout_url: "https://weblogin.umich.edu/cgi-bin/logout?"
  cosign_logout_url: ""
```