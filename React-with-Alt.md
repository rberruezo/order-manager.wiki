## React with Alt

Consider a following components' tree:
```
<Foo>
  <Bar>
    <Baz />
  <Bar>
  <Abc />
</Foo>
```
Most of state will go to the top-level `<Foo>` component. This is the only component you have an access to from outside. It’s commonly seen that `<Foo>` component has some kind of setData function defined, just to take data from the outside world. Then it’s passed down in the tree as properties. That extends the root component `<Foo>` responsibilities. Not cool, since such root components tend to grow in terms of code and complexity.

Alt introduces an idea of stores where you keep your data. Any component can register to such store. When data in the store updates, all registered components gets new version of data from the store.

So, without Alt we had:
```
<Foo> // setData(data) { this.setState(data); }
  <Bar dataBarNeeds={this.state.dataBarNeeds1}>
    <Baz dataBazNeeds={this.state.dataBazNeeds} />
  </Bar>
  <Abc dataAbcNeeds={this.state.dataAbcNeeds} />
</Foo>
```
And with Alt we have:
```
<Foo> // Listening for FooDataStore
  <Bar> // Listening for BarDataStore
    <Baz /> // Listening for BazDataStore
  </Bar>
  <Abc /> // Listening for AbcDataStore
</Foo> 
```
### Stores

A component can listen to as many stores as it needs.
Stores allow components in deeper levels of components tree to get data directly.
It simplifies the flow of data in your application.

### Actions

Since store data can change, there must be something which triggers the change.
That’s why Alt have the concept of actions. Stores subscribe to actions - everytime someone triggers the action, the registered store is notified about it.

### Data Flow

It creates unidirectional data flow.
Components gets data from stores and emits actions, which updates stores.

_Source: http://reactkungfu.com/2015/07/react-with-flux-by-example-simple-todo-list-dissected/_