Welcome to the tomosta-react-sample wiki!

```html
<div class="cont">
  <h1>
    <div class="display"><p>0</p></div>
  </h1>
  <button class="btn btn-primary" onclick="refresh()">Push Random</button>

  <h2 class="mt-4">Starting Setting</h2>

  <ul>
    <li>npx create-react-app tomosta-react-sample</li>
    <li>npx create-react-app tomosta-react-sample</li>
  </ul>

  <p><a href="https://www.youtube.com/watch?v=Zo_IIzj93xc">React入門 #04：JSXで HTMLを作ろう</a></p>
</div>
```


```js
// class App extends React.Component {
//   constructor() {
//     super();
//     this.message = 'World'; 
//   }
//   render() {
//     return (<h1>Hello {this.message}</h1>);
//   }
// }
// ReactDOM.render(<App/>, window.root);

let dom = document.querySelector('.display');

let refresh = () => {
  let num = Math.floor(Math.random() * 6) + 1;

  let el = React.createElement(
    'p', {}, num
  )
  ReactDOM.render(el, dom);
}



```