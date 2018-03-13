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

## AuthenticationView Example
```javascript
import React, { Component } from 'react'
import { WebView, StatusBar, View } from 'react-native'
import Turbolinks from 'react-native-turbolinks'
import Constants from './../Constants';

const signInUrl = Constants.baseUrl + '/users/sign_in'

export default class AuthenticationView extends Component {

  handleShouldStartLoadWithRequest = (navState) => {
    if (navState.url == signInUrl) return true
    setTimeout(() => { StatusBar.setBarStyle('default') }, 800)
    setTimeout(() => { Turbolinks.reloadSession() }, 900)
    Turbolinks.dismiss()
    return false
  }

  render() {
    return (
        <View style={{ flex: 1, backgroundColor: Constants.bgColor }} >
          <WebView style={{backgroundColor: 'transparent'}}
                   source={{uri: signInUrl}}
                   userAgent={Constants.userAgent}
                   onShouldStartLoadWithRequest={this.handleShouldStartLoadWithRequest}/>
        </View>
    )
  }
}
```

## ProfileView Example
```javascript
import React, { Component } from 'react'
import { NavigatorIOS, WebView, View } from 'react-native'
import Turbolinks from 'react-native-turbolinks'
import Constants from './../Constants';

const baseUrl = Constants.baseUrl + '/'
const profileUrl = Constants.baseUrl + '/users/profile'
const logoutUrl = Constants.baseUrl + '/users/sign_out'

export default class ProfileView extends Component {

  render() {
    return (
      <NavigatorIOS initialRoute={{component: MyScene, title: 'Profile'}}
                    tintColor={Constants.primaryColor}
                    leftButtonTitle="Done"
                    onLeftButtonPress={() => Turbolinks.dismiss()}
                    style={{flex: 1}}/>
    )
  }
}

class MyScene extends Component {

  handleShouldStartLoadWithRequest = (navState) => {
    if (navState.url == profileUrl) return true
    if (navState.url == logoutUrl) return true
    if (navState.url == baseUrl) setTimeout(() => Turbolinks.reloadSession(), 800)
    if (navState.url != baseUrl) setTimeout(() => Turbolinks.visit({url: navState.url}), 800)
    Turbolinks.dismiss()
    return false
  }

  render() {
    return (
        <View style={{ flex: 1, backgroundColor: Constants.bgColor }} >
        <WebView style={{backgroundColor: 'transparent'}}
                 source={{uri: profileUrl}}
                 userAgent={Constants.userAgent}
                 onShouldStartLoadWithRequest={this.handleShouldStartLoadWithRequest}/>
        </View>
    )
  }
}
```