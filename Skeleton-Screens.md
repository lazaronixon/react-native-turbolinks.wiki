This Wiki show you how to use React Native Turbolinks integrated with [react-native-svg](https://github.com/react-native-community/react-native-svg) and [react-native-animatable](https://github.com/oblador/react-native-animatable) to replace default loading spinner with a animated skeleton screen that Improve perceived waiting time of your app.

### SkeletonView
```javascript
import React, { Component } from 'react'
import { StyleSheet, View, Dimensions, Platform } from 'react-native'
import * as Animatable from 'react-native-animatable';
import Svg,{ Circle, Rect } from 'react-native-svg'
import Constants from './../Constants';

export default class SkeletonView extends Component {

  state = { dims: Dimensions.get('window') }

  componentDidMount() {

    Dimensions.addEventListener('change', this.handleDimensionsChange)
  }

  componentWillUnmount() {
    Dimensions.removeEventListener('change', this.handleDimensionsChange)
  }

  handleDimensionsChange = (dimensions) => {
    this.setState({ dims: dimensions['window'] })
  };

  widthPerc(value) { return parseInt((this.state.dims.width * value) / 100) }

  render() {
    return (
      <View style={styles.container}>
        <Animatable.View animation="fadeOut" iterationCount="infinite" direction="alternate" useNativeDriver>
          <Svg height="540" width={this.widthPerc(97)}>
            <Rect x="0" y="5" rx="5" ry="5" width={this.widthPerc(97)} height="470" fill="white"/>
            <Rect x="8" y="25" width="260" height="15" fill="#dee2e6"/>
            <Rect x="0" y="60" width={this.widthPerc(97)} height="1" fill="#dee2e6"/>
            <Rect x="8" y="70" width={this.widthPerc(93)} height="350" fill="#dee2e6"/>
            <Rect x="8" y="430" width="240" height="13" fill="#dee2e6"/>
            <Rect x="8" y="450" width="200" height="13" fill="#dee2e6"/>
          </Svg>
        </Animatable.View>
      </View>
    )
  }
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    alignItems: 'center',
    backgroundColor: Constants.bgColor,
    paddingTop: Platform.OS === 'ios' ? 64 : 0,
  }
})
```

### Usage
```javascript
Turbolinks.startSingleScreenApp({ url: Constants.baseUrl }, { loadingView: 'SkeletonView' })
```

### Resource
http://blog.iamsuleiman.com/stop-using-loading-spinner-theres-something-better/