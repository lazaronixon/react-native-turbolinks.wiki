This Wiki show you how to use React Native Turbolinks integrated with [cheerio](https://github.com/cheeriojs/cheerio).

### Installation
```
$ npm install cheerio-without-node-native --save
```

### Warning
Original cheeriojs doesn't work with react-native. You should use this [cheerio-without-node-native](https://github.com/oyyd/cheerio-without-node-native). 
You can parse html executing functions on page too, without need this lib.

### Attention
You can made the same thing without any library. Just write some js on server and execute it using evaluateJavascript method.

## Basic Usage
```javascript
import React, { Component } from 'react'
import Turbolinks from 'react-native-turbolinks'

const cheerio = require('cheerio-without-node-native')

export default class App extends Component {

  componentDidMount() {
    Turbolinks.addEventListener('turbolinksVisit', this.handleVisit)
    Turbolinks.addEventListener('turbolinksError', this.handleError)
    Turbolinks.addEventListener('turbolinksVisitCompleted', this.handleVisitCompleted)
    Turbolinks.startSingleScreenApp({url: 'http://MYIP:9292'})
  }

  handleVisit = (data) => {
    Turbolinks.visit({url: data.url, action: data.action})
  }

  handleError = (data) => {
    alert(data.description)
  }

  handleVisitCompleted = (data) => {
    const script = 'document.documentElement.outerHTML'
    Turbolinks.evaluateJavaScript(script).then((source) => {
      const $ = cheerio.load(source)

      let title = $('h1').first().text()
      Turbolinks.renderTitle(title, null)

      let actions = $('a').map((i, el) => { return { id: i,  title: $(el).text() } }).get()
      Turbolinks.renderActions(actions)
    })
  }

  render() {
    return null
  }
}
```