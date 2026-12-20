---
title: Props
publish: true
date created: 2026-12-19
tags:
  - frontend
flashcards:
  q-rtf9: { nid: 1797765412700, hash: he9t34h3, sync: jrjmveew }
  q-vm9w: { nid: 1797765412761, hash: kagmwmqx, sync: 6rtkg9ec }
  q-9nvx: { nid: 1797765412836, hash: z2p7apvq, sync: 5xefkavw }
  q-xvmq: { nid: 1797765412911, hash: ycrik4vw, sync: cn3kqiqf }
  q-2dhg: { nid: 1797765412986, hash: 4ahj2mdy, sync: tu3ty3pi }
---
## Props #card

**Props (Properties)** are data passed from a parent component to a child component in React.

They allow components to communicate with each other and make components reusable.

The main idea is that a parent component can pass data to a child component, and the child can use that data.

> [!example] Simple Example
> Imagine we have a component that displays a user's name.
> 
> The parent component passes the name to the child component using props.
> 
> ```
> function App() {
>   return <User name="Reyhaneh" />;
> }
> 
> function User(props) {
>   return <h1>Hello, {props.name}!</h1>;
> }
> ```
> 
> Here:
> 
> - `App` is the parent component.
>     
> - `User` is the child component.
>     
> - `name="Reyhaneh"` is a prop.
>     
> - `props.name` accesses the value passed by the parent.
>     
> 
> The result displayed on the webpage is:
> 
> ```
> Hello, Reyhaneh!
> ```
^q-rtf9

## Props Destructuring #card

Instead of writing `props.name`, we can use destructuring:

```
function User({ name }) {
  return <h1>Hello, {name}!</h1>;
}
```

Both examples do the same thing.
^q-vm9w

## Props Can Have Different Types #card

Props can contain different kinds of data:

```
<User
  name="Reyhaneh"
  age={25}
  isLoggedIn={true}
/>
```

For TypeScript, we can define the types of props:

```
type UserProps = {
  name: string;
  age: number;
  isLoggedIn: boolean;
};

function User({ name, age, isLoggedIn }: UserProps) {
  return (
    <div>
      <p>Name: {name}</p>
      <p>Age: {age}</p>
      <p>Logged in: {String(isLoggedIn)}</p>
    </div>
  );
}
```
^q-9nvx

## Important Characteristics of Props #card

- Props are passed from parent components to child components.
    
- Props allow components to receive data.
    
- Props can contain strings, numbers, booleans, objects, arrays, and even functions.
    
- Props are read-only: a child component should not directly modify its props.
    
- Different instances of the same component can receive different props.
^q-xvmq
    

## Props vs. State #card

These two concepts are related but different.

|Props|State|
|---|---|
|Data passed from a parent component.|Data managed by a component or other state-management mechanism.|
|Read-only for the receiving component.|Can be updated through the appropriate state mechanism.|
|Used to pass data between components.|Used to manage changing data.|
|Changes when the parent provides new values.|Changes when an update is triggered.|

**Remember:**

- **Props** = Data a component receives.
    
- **State** = Data a component manages.
    

For example, a parent component can pass a user's name to a child using props, while the child can manage whether a menu is open or closed using state.

---
[[Frontend]]
^q-2dhg