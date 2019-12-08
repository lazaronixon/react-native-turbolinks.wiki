This Wiki show you how to use React Native Turbolinks integrated with [React Native Form Sheet](https://github.com/lazaronixon/react-native-form-sheet).

### Installation
```
$ yarn add react-native-form-sheet
$ cd ios && pod install && cd .. # CocoaPods on iOS needs this extra step
```

## Basic Usage
```javascript
import React, { Component } from 'react'
import Turbolinks from 'react-native-turbolinks'
import FormSheet from 'react-native-form-sheet';

export default class App extends Component {

  componentDidMount() {
    Turbolinks.addEventListener('turbolinksVisit', this.handleVisit)
    Turbolinks.addEventListener('turbolinksError', this.handleError)
    Turbolinks.addEventListener('turbolinksTitlePress', this.handleTitlePress)
    Turbolinks.startSingleScreenApp({url: 'http://MYIP:9292'})
  }

  handleVisit = (data) => {
    Turbolinks.visit({url: data.url, action: data.action, title: 'Show Dialog ▼'})
  }

  handleError = (data) => {
    alert(data.description)
  }

  handleTitlePress = (data) => {
    FormSheet.present({component: 'NumbersView', width: 280, height: 380})
  }

  render() {
    return null
  }
}
```