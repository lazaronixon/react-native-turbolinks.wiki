This Wiki show you how to implement a simple TabBar app.

## Basic Usage
```javascript
import React, { Component } from 'react'
import Turbolinks from 'react-native-turbolinks'

const baseUrl = 'http://MYIP:9292'

export default class App extends Component {

  componentDidMount() {
    Turbolinks.addEventListener('turbolinksVisit', this.handleVisit)
    Turbolinks.addEventListener('turbolinksError', this.handleError)
    Turbolinks.setTabBar({routes: [{tabTitle: 'App', title: 'Home', url: baseUrl}, {tabTitle: 'One', url: baseUrl + '/one'}, {tabTitle: 'Two', title: 'Numbers', component: 'NumbersView'}]})
  }

  handleVisit = (data) => {
    Turbolinks.visit({url: data.url, action: data.action})
  }

  handleError = (data) => {    
    alert(data.description)
    //Turbolinks.replaceTabWith(data.tabIndex, {component: 'ErrorView'})
  }

  render() {
    return null
  }
}
```