> Speaker: [Michal Honc](https://www.linkedin.com/in/michalhonc/)

## Resources
* [Recording](https://drive.google.com/file/d/1BTv6P-S1zGdoexsVfZBPR3wW4NFVR7vj/view?usp=sharing) (Gdrive)
* [Slides](https://docs.google.com/presentation/d/1NAZZd2mfLfx9g5_VrWSlENrxXRmavXZf5vVNp4LMMXk/edit?usp=sharing) (Gslides)
* [Slides](https://drive.google.com/file/d/1l_K6Pt2XnMr0Llewit1en0H_NAkdNS6a/view?usp=sharing) (PDF)

***

## React
- Open source library from Meta for building user interfaces
- React is simple. Not easy, simple
- It's a library. Not a framework. Apart some tools like JSX, you are using only vanilla javascript.

## React vs React-DOM
- Up until React version 0.14 ReactDOM was shipped within React
- React is library for building user interfaces
- Whereas ReactDOM is complimentary library to React which connects React and the browser DOM

- Why did they extract ReactDOM?
  - React library by itself is then applicable to more environments than just the browser
  - Thats why we have React Native which is leveraging React under macOS, Android and Windows

## DEMO: Javascript

- Start with Javascript to add a basic button
- Converting vanilla Javascript code to ReactJS

Demo

0. Prepare server
- `yarn global add serve`
- `serve` within the folder

1. Create basic HTML structure

```html
<!DOCTYPE html>
<html>
  <head>
    <title>ReactJS Crash course</title>
  </head>
  <body></body>
</html>
```

2. Add root element

```diff
<head>
    <title>ReactJS Crash course</title>
</head>
<body>
+   <div id="root"></div>
</body>
```

3. Add button element

```diff
<body>
    <div id="root"></div>
+
+   <script>
+       const rootElement = document.getElementById('root')
+       const buttonElement = document.createElement('button')
+
+       function handleOnClick(event) {
+           alert('Button clicked')
+       }
+
+       buttonElement.innerHTML = 'Click me'
+       buttonElement.className = 'button'
+       buttonElement.addEventListener('click', handleOnClick)
+
+       rootElement.append(buttonElement)
+   </script>
</body>
```

## DEMO: ReactJS without JSX

- Now we will convert vanilla javascript to ReactJS code that does the same
- First we need to add ReactJS to the page
  - In normal scenario you would have a proper compiler
  - To save time and space we will use Unpackage to load UMD versions of our package (ReactJS)
  - We'll load development version that is not minified

1. Add unpackage scripts to body before our ReactJS code to inject React

```diff
<body>
    <div id="root"></div>

+   <script src="https://unpkg.com/react@18/umd/react.development.js" crossorigin></script>
+   <script src="https://unpkg.com/react-dom@18/umd/react-dom.development.js" crossorigin></script>

    <script>
```

2. Rewrite `document` to `React` for `buttonElement`

```diff
-   const buttonElement = document.createElement('button')
+   const buttonElement = React.createElement('button')
```

3. Convert JS attributes to React createElement as second argument

```diff
-   const buttonElement = React.createElement('button')
-   buttonElement.innerHTML = 'Click me'
-   buttonElement.className = 'button'
-   buttonElement.addEventListener('click', handleOnClick)
+   const buttonElement = React.createElement('button', {
+       className: 'button',
+       children: 'Click me',
+       onClick: handleOnClick,
+   })
```

4. In browser run the code which should result in [object Object]

```diff
-   rootElement.append(buttonElement)
+   const root = ReactDOM.createRoot(rootElement)
+   root.render(buttonElement)
```

5. We would want to add an input element that can be submitted

```diff
    const buttonElement = React.createElement('button', {
        className: 'button',
        children: 'Click me',
        onClick: handleOnClick,
    })
+
+   const inputElement = React.createElement('input', {
+       placeholder: 'Enter value',
+       type: "text",
+       name: "value",
+   })
```

6. To comply HTML semantic and how the browser works with forms we should wrap both elements in `form` element

```diff
    const buttonElement = document.createElement('button')

-   function handleOnClick(event) {
-       alert('Button clicked')
-   }

    const buttonElement = React.createElement('button', {
        className: 'button',
        children: 'Click me',
-       onClick: handleOnClick,
    })

+   function handleOnSubmit(event) {
+       event.preventDefault()
+       const formData = new FormData(event.target)
+       const value = formData.get('value')
+
+       console.log(value)
+   }
+
+   const formElement = React.createElement('form', {
+       onSubmit: handleOnSubmit,
+       children: '???',
+   })

    const root = ReactDOM.createRoot(rootElement)
-   root.render(buttonElement)
+   root.render(formElement)
```

7. But how do we add multiple children to formElement? Lets do some nesting
-   We can add it as array of children to `children` which throws some error regarding keys
-   or we can add each child as individual params in createElement which fixes the error for now
```diff
+   const formElement = React.createElement('form', {
+       onSubmit: handleOnSubmit,
-       children: '???',
+   }, inputElement, buttonElement)
```

- With that we have fully functional form written in React

## DEMO: ReactJS with JSX
1. We will add standalone compiler written in JS and change script type to let Babel know what to compile 
```diff
     <script src="https://unpkg.com/react@18/umd/react.development.js" crossorigin></script>
     <script src="https://unpkg.com/react-dom@18/umd/react-dom.development.js" crossorigin></script>
+    <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>

-    <script>
+    <script type="text/babel">
```

2. Show the compiled JS in the browser
3. Add JSX button element which is equivalent to `createElement` which will be working with current setup
```diff
+   const buttonElement = <button className="button">Click me</button>
-   const jsButtonElement = React.createElement('button', {
```
- Such syntax is a visual aid

4. Replace `inputElement` with the same logic
```diff
-   const jsInputElement = React.createElement('input', {
+   const inputElement = <input placeholder="Enter a value" type="text" name="value">
```

5. Now rewrite `formElement` without interpolation
```diff
-      const formElement = React.createElement('form', {
-        onSubmit: handleOnSubmit,
-      }, inputElement, buttonElement)

+      const formElement = (
+        <form onSubmit="???">
+           ???inputElement
+           ???buttonElement
+        </form>
+      )
```
- We added curly braces as prevention for automatic semicolon insertion pitfalls
6. How do we get Javascript into JSX? Interpolation

- imagine it like Javascript interpolation with template literals

```js
const name = 'Michal'
const surname = 'Honc'
const fullName = `${name} ${surname}`
```

- with that we can insert expressions into a string (not statements)

```diff
const name = 'Michal'
const surname = 'Honc'
- const fullName = `${name} ${surname}`
+ const fullName = `${name} ${if (surname.length > 2) { .. }}`
+ const fullName = if (surname.length > 2) { .. }
+ const fullName = `${name} ${surname.length > 2 ? surname : ''}`
```

7. With that in mind we can use same interpolation process with JSX
```diff
    const formElement = (
-        <form onSubmit="???">
+        <form onSubmit={handleOnSubmit}>
-           ???inputElement
-           ???buttonElement
+           {inputElement}
+           {buttonElement}
         </form>
       )
```

## DEMO: Components
- Since crucial aspect of programming is reusing logic we can abstract JSX into a React component
1. Lets make a function that use parameters and passes them to JSX
```diff
    const inputElement = <input placeholder="Enter a value" type="text" name="value" />
+      function getInputElement({ name }) {
+        return <input placeholder={`Enter a ${name}`} id={name} type="text" name={name} />
+      }
```

2. We can now call this function in `formElement` which will result in the same code
```diff
       const formElement = (
         <form onSubmit={handleOnSubmit}>
-          {inputElement}
-          {buttonElement}
+          {getInputElement({ name: 'name' })}
+          {getInputElement({ name: 'surname' })}
         </form>
       )
```

3. We have to also modify the `handleOnSubmit` function for new input
```diff
       function handleOnSubmit(event) {
         event.preventDefault()
         const formData = new FormData(event.target)
-        const value = formData.get('value')
+        const name = formData.get('name')
+        const surname = formData.get('surname')

-        console.log(value)
+        console.log(`${name} ${surname}`)
       }
```

4. For the `React.createElement` we can also pass the function that creates the div so we can create element that way
```diff
+          const inputElement = React.createElement(getInputElement, { name: 'name' })

-          {getInputElement({ name: 'name' })}
+          {inputElement}
```

5. If you remember we can use created elements from `React.createElement` as JSX
```diff
+       const jsElement = React.createElement('div', {}, 'children')
+       const jsxElement = <div>children</div>

```

6. So for this case, we should be able to traverse the JSX element
```diff
        const inputElement = React.createElement(getInputElement, { name: 'name' })
+       // <getInputElement name="name" />        

       const formElement = (
         <form onSubmit={handleOnSubmit}>
-          {getInputElement({ name: 'name' })}
+          <getInputElement name="name" />  
+          {getInputElement({ name: 'surname' })}
         </form>
       )
```

- check in browser if it works
- In the DOM inspector we will see <getInputElement> instead of React element
- React component cannot be used as lowercased elements since that collides with HTML components

7. Lets make the first letter uppercase
```diff
-       const inputElement = React.createElement(getInputElement, { name: 'name' })
-       function getInputElement({ name }) {
+       function InputElement({ name }) {
         return <input placeholder={`Enter a ${name}`} id={name} type="text" name={name} />
       }        

       const formElement = (
         <form onSubmit={handleOnSubmit}>
-          <getInputElement name="name" />  
+          <InputElement name="name" />
+          <InputElement name="surname" />  
-          {getInputElement({ name: 'surname' })}
+          <button className="button">Submit</button>
         </form>
       )
```

## DEMO: Fragment
1. Lets add input label
```diff
-      function InputElement({ name }) {
-        return <input placeholder={`Enter a ${name}`} id={name} type="text" name={name} />
+      function InputElement({ name, placeholder, label }) {
+        return (
+            <label htmlFor={name}>{label}</label>
+            <input placeholder={`Enter a ${name}`} id={name} type="text" name={name} />
+        )
       }
```

2. Lets add according props
```diff
       const formElement = (
         <form onSubmit={handleOnSubmit}>
-          <InputElement name="name" />
-          <InputElement name="surname" />
+          <InputElement name="name" placeholder="Michal" label="Name: " />
+          <InputElement name="surname" placeholder="Honc" label="Surname: " />
           <button className="button">Submit</button>
         </form>
       )
```

- lets run it
- it fails because I am adding two elements on the same level without a parent

3. Why is that? Lets convert it to `createElement`
```diff
       function InputElement({ name, placeholder, label }) {
         return (
             <label htmlFor={name}>{label}</label>
             <input placeholder={`Enter a ${name}`} id={name} type="text" name={name} />
         )
       }

+       const InputElement = React.createElement(???, { name, placeholder, label})

       function InputElement({ name, placeholder, label }) {
         return (
+             <React.Fragment>
                <label htmlFor={name}>{label}</label>
                <input placeholder={`Enter a ${name}`} id={name} type="text" name={name} />
+             </React.Fragment>
         )
       }

+         <div>
           <InputElement name="name" placeholder="Michal" label="Name: " />
+         </div>
+         <div>
             <InputElement name="surname" placeholder="Honc" label="Surname: " />
+         </div>
```
- This can be written as `<> </>`

## DEMO: State with arrays
- Switch to create-react-app or wrap code in root function so we can call React hooks

```diff
function App() {
+ let user = null

  function handleOnSubmit(event) {
    event.preventDefault();
    const formData = new FormData(event.target);
    const name = formData.get("name");
    const surname = formData.get("surname");
    const newUser = { id: name + surname, name, surname };

-    console.log(`${name} ${surname}`)
+    user = newUser
  }

+  <pre>
+   {JSON.stringify(user, null, 4)}
+  </pre>
```

- that wont do nothing on submit since its no reactive

1. Lets fix it with reactive state
```diff
+ import { useState } from 'react'

function App() {
- let user = null
+ const [user, setUser] = useState(null)

  function handleOnSubmit(event) {
    event.preventDefault();
    const formData = new FormData(event.target);
    const name = formData.get("name");
    const surname = formData.get("surname");
    const newUser = { id: name + surname, name, surname };

-    user = newUser
+    setUser(newUser)
  }
```

2. Add more users to test array rendering
```diff
function App() {
- const [user, setUser] = useState(null)
+ const [users, setUsers] = useState([])

  function handleOnSubmit(event) {
    event.preventDefault();
    const formData = new FormData(event.target);
    const name = formData.get("name");
    const surname = formData.get("surname");
    const newUser = { id: name + surname, name, surname };

-    setUser(newUser)
+    setUsers((prevUsers) => [...prevUsers, newUser])
  }
```

3. Now that gives us an array. What to do with that?
```diff
+      <ol>
+        {users.map((user) => (
+          <li>
+            <span>{`${user.name} ${user.surname}`}</span>
+          </li>
+        ))}
+      </ol>
```

- map works because it returns new array
- forEach returns undefined and changes current array
- we see an error in console for keys.. does not affect anything

4. Lets add an option to delete user

```diff
+  function removeUser(id) {
+    setUsers((prevUsers) => {
+      return prevUsers.filter((prevUser) => prevUser.id !== id);
+    });
+  }
       <ol>
         {users.map((user) => (
           <li>
             <span>{`${user.name} ${user.surname}`}</span>
+            <button onClick={() => removeUser(user.id)}>‚ùå</button>
           </li>
         ))}
       </ol>
```

5. Lets add an input that add possibility to fix typo in `surname`
```diff
       <ol>
         {users.map((user) => (
           <li>
             <span>{`${user.name} ${user.surname}`}</span>
+            <input defaultValue={user.surname} />
             <button onClick={() => removeUser(user.id)}>‚ùå</button>
           </li>
         ))}
       </ol>
```
- Without changing the input defaultValue delete and add new items.. 
- Everything should work just fine
- Then lets fix a typo at some middle surname
- Delete anything above the update surname

- Input are now wrong?!

6. Back to presentation with explanation why React needs keys
- Adding index as key make the warning go away but doesn't fix the issue

7. Fix it with key
```diff
       <ol>
         {users.map((user) => (
-          <li>
+          <li key={user.id}>
             <span>{`${user.name} ${user.surname}`}</span>
             <input defaultValue={user.surname} />
             <button onClick={() => removeUser(user.id)}>‚ùå</button>
           </li>
         ))}
       </ol>
```
- Now it works correctly 🚀 🤘
