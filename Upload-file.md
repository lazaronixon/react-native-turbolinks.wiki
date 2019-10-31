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

### Basic Usage

## React Native
```javascript
import React, { Component } from 'react'
import Turbolinks from 'react-native-turbolinks'

const ImagePicker = require('react-native-image-picker')
const postUploadPath = '/posts/upload/'
const baseUrl = 'http://MYIP:3000'

export default class App extends Component {

  componentDidMount() {
    Turbolinks.addEventListener('turbolinksVisit', this.handleVisit)
    Turbolinks.addEventListener('turbolinksError', this.handleError)
    Turbolinks.startSingleScreenApp({url: baseUrl})
  }

  handleVisit = (data) => {
    if (data.path.startsWith(postUploadPath)) {
      this.handleUpload(data.path)
    } else {
      Turbolinks.visit({url: data.url, action: data.action})
    }
  }

  handleError = (data) => {
    alert(data.description)
  }

  handleUpload = (path) => {
    let postId = path.replace(postUploadPath, '')
    let postsUrl =  baseUrl + '/posts/' + postId

    ImagePicker.showImagePicker(null, (photo) => {
      if (photo.uri) {
        const header = new Headers({
          'X-Requested-With': 'XMLHttpRequest',
          'Accept': 'application/json'
        })

        const data = new FormData()
        data.append('post[image]', { uri: photo.uri, type: photo.type, name: photo.fileName })

        fetch(postsUrl, { method: 'put', headers: header, body: data })
          .then(res => { Turbolinks.visit({url: postsUrl}) })
      }
    });
  }

  render() {
    return null
  }
}
```

## Rails

###
```ruby
class ApplicationController < ActionController::Base
  protect_from_forgery unless: -> { request.format.json? }
end
```

```ruby
class PostsController < ApplicationController
  before_action :set_post, only: [:show, :edit, :update, :destroy]

  def index
    @posts = Post.all
  end

  def show
  end

  def new
    @post = Post.new
  end

  def edit
  end

  def create
    @post = Post.new(post_params)

    respond_to do |format|
      if @post.save
        format.any(:html, :js) { redirect_to @post, notice: 'Post was successfully created.' }
        format.json { render :show, status: :created, location: @post }
      else
        format.any(:html, :js) { render :new }
        format.json { render json: @post.errors, status: :unprocessable_entity }
      end
    end
  end

  def update
    respond_to do |format|
      if @post.update(post_params)
        format.any(:html, :js) { redirect_to @post, notice: 'Post was successfully updated.' }
        format.json { render :show, status: :ok, location: @post }
      else
        format.any(:html, :js) { render :edit }
        format.json { render json: @post.errors, status: :unprocessable_entity }
      end
    end
  end

  def destroy
    @post.destroy
    respond_to do |format|
      format.any(:html, :js) { redirect_to posts_url, notice: 'Post was successfully destroyed.' }
      format.json { head :no_content }
    end
  end

  private
    # Use callbacks to share common setup or constraints between actions.
    def set_post
      @post = Post.find(params[:id])
    end

    # Never trust parameters from the scary internet, only allow the white list through.
    def post_params
      params.require(:post).permit(:title, :content, :image)
    end

end
```

```erb
# views/posts/index.html.erb

<p id="notice"><%= notice %></p>

<h1>Posts</h1>

<table>
  <thead>
    <tr>
      <th>Title</th>
      <th>Content</th>
      <th colspan="4"></th>
    </tr>
  </thead>

  <tbody>
    <% @posts.each do |post| %>
      <tr>
        <td><%= post.title %></td>
        <td><%= post.content %></td>
        <td><%= link_to 'Show', post %></td>
        <td><%= link_to 'Edit', edit_post_path(post) %></td>
        <td><%= link_to 'Upload', "posts/upload/#{post.id}" %></td>
        <td><%= link_to 'Destroy', post, method: :delete, data: { confirm: 'Are you sure?', remote: true } %></td>
      </tr>
    <% end %>
  </tbody>
</table>

<br>

<%= link_to 'New Post', new_post_path %>
<%= link_to 'Back', posts_path %>
```

## Resources
- [How to upload photo/file in react-native](https://github.com/g6ling/React-Native-Tips/tree/master/How_to_upload_photo%2Cfile_in%20react-native)
- [React Native Image Picker](https://github.com/react-community/react-native-image-picker)
- [Active Storage Overview](http://edgeguides.rubyonrails.org/active_storage_overview.html)



