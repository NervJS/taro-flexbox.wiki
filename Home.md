Taro 是一套遵循 React 语法规范的多端开发解决方案，但是目前当我们使用 Taro 的时候，在不同端上的开发体验是不一致的，所以我们在这里提供一套多端统一的解决方案，以最小差异的方式向开发者提供更好的开发体验，flexbox 虽然并不是所有属性都可以全平台适应的，但是它在全平台支持，而且所有平台可以很容易通过它来绘制通用性很高的页面，这也就是为什么我们选择 flexbox 方案来完成这个跨端项目。

不同的平台如 Web、React-Native、微信小程序等各有特色，平台之间的差异很大，会导致很多额外的开发成本。那么如果我们想要完成一个多端项目该怎么做呢？

我们开始从比较容易入手的方向考虑，如果采用模块化组件或是 css-in-js 的方案去完成样式的构建会是一个好的方案么？

在目前的前端生态中，模块化组件开发会是个很棒的方案，覆盖开发模式下构建开箱即用的组件同时可以提供方法来覆盖样式再好不过了，但是如果放到小程序开发的模式中，这就会有个很严重的问题，那就是如果我们在层级样式表中写到的样式，是不能直接传给组件来覆盖样式的，组件和组件的隔离在不同小程序中很难被打破。

```jsx
/* CustomComp.js */
export default class CustomComp extends Component {
  static defaultProps = {
    className: ''
  }

  render () {
    return <View className={this.props.className}>这段文本的颜色不会由组件外的 class 决定</View>
  }
}

/* MyPage.js */
export default class MyPage extends Component {
  render () {
    return <CustomComp className="red-text" />
  }
}
```
```css
/* MyPage.scss */
.red-text {
  color: red;
}
```

如果大家尝试上述的写法，会发现 red-text 类中的样式并没有生效，那么在这种情况下我们如果考虑是使用 css-in-js 会好么？很遗憾，如果你使用它，我们将不会为这些需要运行时处理的样式补全前缀。

这两个方案都不是合适的方案，那么我们该怎么做呢？试着去打破小程序的组件限制么？我们在微信小程序官方的文档中找到 externalClasses 这个方法，可以先来尝试。

```jsx
/* CustomComp.js */
export default class CustomComp extends Component {
  static externalClasses = ['my-class']

  render () {
    return <View className="my-class">这段文本的颜色由组件外的 class 决定</View>
  }
}

/* MyPage.js */
export default class MyPage extends Component {
  render () {
    return <CustomComp className="red-text" />
  }
}
```
```css
/* MyPage.scss */
.red-text {
  color: red;
}
```

但是这也并非所有的开发平台都能够提供给开发者相关的方法，所以我们只能转换目光到另一个 addGlobalClass 方法上，这个方法不仅在所有小程序都能够支持，Taro 在 React Native 端也提供了同样的方法给大家，这样我们也可以避开 css modules 这个体验稍差的方法。

```jsx
/* CustomComp.js */
export default class CustomComp extends Component {
  static options = {
    addGlobalClass: true
  }

  render () {
    return <View className="red-text">这段文本的颜色由组件外的 class 决定</View>
  }
}
```
```css
/* 组件外的样式定义 */
.red-text {
  color: red;
}
```

如果大家希望直接使用我们已经提供的 flexbox 样式可以按如下方法在自己全局的层级样式表中引入我们已经提供的样式。

```scss
@import './asset/flex.scss';
```

那么关于 flexbox 的部分大家可以跟着项目来梳理知识，值得注意的是在 flexbox 布局中 justify-content 属性的 space-evenly 值和 gap 属性在 web 端通用性很低，所以并没有添加到项目中和其他的属性一起介绍。

希望这篇文章可以为你提供一些帮助。