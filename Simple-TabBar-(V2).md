This Wiki show you how to implement a simple TabBar app.

### Install [react-navigation](https://reactnavigation.org)
```
$ npm install --save react-navigation
```

## App.js
```javascript
import React, { Component } from 'react'
import Turbolinks from 'react-native-turbolinks'

export default class App extends Component {

  componentDidMount() {
    Turbolinks.startSingleScreenApp({component: "TabbedView"})
  }

  render() { return null }
}
```

## TabbedView.js
```javascript
import React, { Component } from 'react'
import { View, Text, StyleSheet, Platform }from 'react-native'
import { createBottomTabNavigator } from 'react-navigation';

export default class TabbedView extends Component {

  constructor(props) {
    super(props)
    this.BottomTabNavigator = createBottomTabNavigator({ Home: HomeScreen, Settings: SettingsScreen })
  }

  render() {
      var { BottomTabNavigator } = this
      return <BottomTabNavigator detached={true} />
  }
}

class HomeScreen extends React.Component {
  render() {
    return (
      <View style={{ flex: 1, justifyContent: 'center', alignItems: 'center' }}>
        <Text>Home!</Text>
      </View>
    );
  }
}

class SettingsScreen extends React.Component {
  render() {
    return (
      <View style={{ flex: 1, justifyContent: 'center', alignItems: 'center' }}>
        <Text>Settings!</Text>
      </View>
    );
  }
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    paddingTop: Platform.OS === 'ios' ? 64 : 0,
  }
})
```
