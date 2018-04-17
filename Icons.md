This Wiki show you how to use React Native Turbolinks integrated with [React Native Vector Icons](https://github.com/oblador/react-native-vector-icons).

### Installation
```
$ npm install react-native-vector-icons --save
$ react-native link
```

## Basic Usage
```javascript
import React, { Component } from 'react'
import Turbolinks from 'react-native-turbolinks'
import Icon from 'react-native-vector-icons/FontAwesome'

export default class App extends Component {

  componentDidMount = async () => {
    this.setState({cogIcon: await Icon.getImageSource('cog', 20, 'blue')})

    Turbolinks.addEventListener('turbolinksVisit', this.handleVisit)
    Turbolinks.addEventListener('turbolinksError', this.handleError)
    Turbolinks.startSingleScreenApp({url: 'http://MYIP:9292', leftButtonIcon: this.state.cogIcon})
  }

  handleVisit = (data) => {
    Turbolinks.visit({url: data.url, action: data.action})
  }

  handleError = (data) => {
    alert(data.description)
  }

  render() {
    return null
  }
}
```