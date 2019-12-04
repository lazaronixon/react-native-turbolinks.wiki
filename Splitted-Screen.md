Is a good idea provide different experience for tablets and smartphones. React Native Turbolinks use startSplitScreenApp for that, where first argument is a native Component that will be the left screen and second argument is a route that will be the right screen.

### App.js
```javascript
import React, { Component } from 'react'
import { Platform } from 'react-native'
import Turbolinks from 'react-native-turbolinks'
import { baseUrl } from './../app.json'

export default class App extends Component {

  componentDidMount() {
    Turbolinks.addEventListener('turbolinksVisit', this.handleVisit)

    if (Platform.isPad) {
      Turbolinks.startSplitScreenApp('NumbersView', {url: baseUrl}, {messageHandler: 'turbolinksDemo'})
    } else {
      Turbolinks.startSingleScreenApp({url: baseUrl}, {messageHandler: 'turbolinksDemo'})
    }
  }

  handleVisit = (data) => {
    if (data.path == '/numbers') {
      Turbolinks.visit({component: 'NumbersView', title: 'Numbers'})
    } else {
      Turbolinks.visit({url: data.url, action: data.action})
    }
  }

  render() { return null }
}
```
