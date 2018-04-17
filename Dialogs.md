This Wiki show you how to use React Native Turbolinks integrated with [React Native Form Sheet](https://github.com/lazaronixon/react-native-form-sheet).

### Installation
```
$ npm install react-native-form-sheet --save
$ react-native link
```

### Installation iOS
Drop `MZFormSheetPresentationController.framework` and `MZAppearance.framework` from `/node_modules/react-native-form-sheet/ios/` to XCode Embedded Binaries and then check `"Copy items if need"` when it is prompted.
[Install MZFormSheetPresentationController](https://raw.githubusercontent.com/lazaronixon/react-native-form-sheet/master/Example/screenshots/FormSheetTutoIOS.jpg)

### Installation Android
No Steps.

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
    Turbolinks.visit({url: data.url, action: data.action})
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