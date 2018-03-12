This Wiki show you how to use React Native Turbolinks integrated with [Devise](https://github.com/plataformatec/devise).

### How to respond with 401 for an APP request ?
By default devise will repond a unauthenticated request with a redirect(302) for html requests, but we need made it respond with a 401 status.

## Step-1
Set a user-agent to APP.
```javascript
  componentDidMount() {
    Turbolinks.setUserAgent("APPMobile")
    Turbolinks.visit({url: Constants.baseUrl}, true)
  }
```

## Step-2
On rails create file `app/lib/custom_failure.rb`
```ruby
class CustomFailure < Devise::FailureApp
  def respond
    is_not_sign_in = request.original_url != new_user_session_url
    is_mobile = request.user_agent.end_with?('SigWebMobile')
    if is_not_sign_in && is_mobile
      http_auth
    elsif http_auth?
      http_auth
    elsif warden_options[:recall]
      recall
    else
      redirect
    end
  end
end
```

## Step-3
And add the following in `config/initializers/devise.rb`:
```ruby
  config.warden do |manager|
    manager.failure_app = CustomFailure
  end
```