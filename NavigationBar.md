This Wiki show you how to use React Native Turbolinks integrated with [React Native Navbar](https://github.com/react-native-community/react-native-navbar).

### Installation
```
$ yarn add react-native-status-bar-height react-native-navbar
```

### ModalView
```javascript
import React, { Component } from 'react'
import { View, StyleSheet, Platform } from 'react-native'
import { getStatusBarHeight } from 'react-native-status-bar-height';
import Turbolinks from 'react-native-turbolinks'
import NavigationBar from 'react-native-navbar'

export default class ModalView extends Component {
  render() {
    return (
      <View style={{flex: 1}}>
        <NavigationBar
          title={{title: 'Modal'}}
          leftButton={{title: 'Close', handler: () => Turbolinks.dismiss()}}
          statusBar={{hidden: true}}
          containerStyle={styles.navBarContainerStyle} />
      </View>
    )
  }
}

const styles = StyleSheet.create({
  navBarContainerStyle: {
    paddingTop: getStatusBarHeight(true),
    backgroundColor: '#fff',
    borderBottomColor: '#aaa',
    borderBottomWidth: StyleSheet.hairlineWidth,
    justifyContent: 'center',
    height: Platform.select({ android: 56, default: 44 + getStatusBarHeight(true) })
  }
})

```



