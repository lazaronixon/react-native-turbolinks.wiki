This Wiki show you how to use React Native Turbolinks integrated with [React Native Image Picker](https://github.com/react-community/react-native-image-picker) to upload files to rails.

![Example](https://github.com/lazaronixon/react-native-turbolinks/blob/master/Example/screenshots/upload_animation.gif)

### Installation
```
$ yarn add react-native-image-picker
$ cd ios && pod install && cd .. # CocoaPods on iOS needs this extra step
```

### IOS Permissions - Info.plist
```xml
<key>NSPhotoLibraryUsageDescription</key>
<string>$(PRODUCT_NAME) would like access to your photo gallery</string>
<key>NSCameraUsageDescription</key>
<string>$(PRODUCT_NAME) would like to use your camera</string>
<key>NSPhotoLibraryAddUsageDescription</key>
<string>$(PRODUCT_NAME) would like to save photos to your photo gallery</string>
<key>NSMicrophoneUsageDescription</key>
<string>$(PRODUCT_NAME) would like to use your microphone (for videos)</string>
```

## Basic Usage

### ApplicationController.rb
```ruby
class ApplicationController < ActionController::Base
  skip_before_action :verify_authenticity_token
end
```

### React Native
```javascript
import React, { Component } from 'react'
import Turbolinks from 'react-native-turbolinks'
import ImagePicker from 'react-native-image-picker';

const BASE_URL = 'http://192.168.1.104:3000'
const ARTICLES_UPLOAD_REGEX = /articles\/(.*?)\/upload/

export default class App extends Component {

  componentDidMount() {
    Turbolinks.addEventListener('turbolinksVisit', this.handleVisit)
    Turbolinks.addEventListener('turbolinksError', this.handleError)
    Turbolinks.startSingleScreenApp({url: `${BASE_URL}/articles`})
  }

  handleVisit = (data) => {
    if (data.path.match(ARTICLES_UPLOAD_REGEX)) {
      this.handleUpload(data.path)
    } else {
      Turbolinks.visit({url: data.url, action: data.action})
    }
  }

  handleUpload = (path) => {
    ImagePicker.showImagePicker({}, photo => {
      if (photo.uri) {
        fetch(url(), { method: 'put', headers: headers(), body: body() }).then(res => Turbolinks.visit({url: res.url}))

        function url() {
          return `${BASE_URL}/articles/${path.match(ARTICLES_UPLOAD_REGEX)[1]}`
        }

        function headers() {
          return new Headers({ 'Content-Type': 'multipart/form-data', 'Accept': 'application/json' })
        }

        function body() {
          const data = new FormData()
          data.append('article[photo]', { uri: photo.uri, type: photo.type, name: photo.fileName })
          return data
        }
      }
    });
  }

  handleError = (data) => {
    alert(data.description)
  }

  render() { return null }
}
```

### Rails

#### views/articles/index.html.erb
```erb
<p id="notice"><%= notice %></p>

<h1>Articles</h1>

<table>
  <thead>
    <tr>
      <th>Title</th>
      <th>Text</th>
      <th colspan="4"></th>
    </tr>
  </thead>

  <tbody>
    <% @articles.each do |article| %>
      <tr>
        <td><%= article.title %></td>
        <td><%= article.text %></td>
        <td><%= link_to 'Show', article %></td>
        <td><%= link_to 'Edit', edit_article_path(article) %></td>
        <td><%= link_to 'Upload', "articles/#{article.id}/upload" %></td>
        <td><%= link_to 'Destroy', article, method: :delete, data: { confirm: 'Are you sure?', remote: true } %></td>
      </tr>
    <% end %>
  </tbody>
</table>

<br>

<%= link_to 'New Article', new_article_path %>
```

## Resources
- [How to upload photo/file in react-native](https://github.com/g6ling/React-Native-Tips/tree/master/How_to_upload_photo%2Cfile_in%20react-native)
- [React Native Image Picker](https://github.com/react-community/react-native-image-picker)
- [Active Storage Overview](http://edgeguides.rubyonrails.org/active_storage_overview.html)