# Full Stack Development Lab – Record

## Setup (One-time)

**Express (Exp 1–4)**
```bash
mkdir lab && cd lab
npm init -y
npm install express ejs express-session cookie-parser mongoose
```

**React (Exp 5–9)**
```bash
npm create vite@latest myapp -- --template react
cd myapp
npm install
npm install react-router-dom
```

**MongoDB (Exp 4 & 10):** MongoDB server must be running. Shell: `mongosh`

---

# Experiment 1a

## Aim
To write a program in ExpressJS to define a route, handle routes, use route parameters, query parameters and URL building.

## Description
Express handles requests using routes. A route has an HTTP method, a path and a handler function. Route parameters (`/user/:id`) are read using `req.params`, query parameters (`?name=Ravi`) are read using `req.query`. A URL can be built using `URLSearchParams`.

## Program (app.js)
```js
const express = require('express');
const app = express();

app.get('/', (req, res) => res.send('Home Page'));

app.get('/user/:id', (req, res) => res.send(`User ID: ${req.params.id}`));

app.get('/search', (req, res) => {
  res.send(`Name: ${req.query.name}, Age: ${req.query.age}`);
});

app.get('/build', (req, res) => {
  const url = '/search?' + new URLSearchParams({ name: 'Ravi', age: 20 });
  res.send(`Built URL: <a href="${url}">${url}</a>`);
});

app.post('/data', (req, res) => res.send('POST request'));
app.put('/data', (req, res) => res.send('PUT request'));
app.delete('/data', (req, res) => res.send('DELETE request'));

app.listen(3000, () => console.log('Server running on http://localhost:3000'));
```

## Run
```bash
node app.js
```

## Output
```
Terminal:  Server running on http://localhost:3000

/                         ->  Home Page
/user/10                  ->  User ID: 10
/search?name=Ravi&age=20  ->  Name: Ravi, Age: 20
/build                    ->  Built URL: /search?name=Ravi&age=20
```

## Result
Thus the ExpressJS program for routing, route parameters, query parameters and URL building was executed successfully.

---

# Experiment 1b

## Aim
To write a program in ExpressJS to show the working of middleware.

## Description
Middleware are functions that run between the request and the response. They receive `req`, `res` and `next`. Calling `next()` passes control to the next middleware. Types used here: application-level, route-level and error-handling middleware.

## Program (app.js)
```js
const express = require('express');
const app = express();

// Application-level middleware
app.use((req, res, next) => {
  console.log(`${req.method} ${req.url}`);
  next();
});

// Route-level middleware
const checkAge = (req, res, next) => {
  if (req.query.age >= 18) next();
  else res.send('Access denied: age must be 18+');
};

app.get('/', (req, res) => res.send('Home'));
app.get('/adult', checkAge, (req, res) => res.send('Welcome, adult!'));

// Error-handling middleware
app.use((err, req, res, next) => res.status(500).send('Something went wrong'));

app.listen(3000, () => console.log('Server started on port 3000'));
```

## Run
```bash
node app.js
```

## Output
```
Terminal:
Server started on port 3000
GET /adult?age=20
GET /adult?age=10

/adult?age=20  ->  Welcome, adult!
/adult?age=10  ->  Access denied: age must be 18+
```

## Result
Thus the program demonstrating application-level, route-level and error-handling middleware was executed successfully.

---

# Experiment 2a

## Aim
To write a program in ExpressJS using a templating engine.

## Description
A templating engine lets us create HTML pages with dynamic data. EJS (Embedded JavaScript) is used here. `<%= %>` prints a value and `<% %>` runs JavaScript code. `res.render()` sends data to the template.

## Program
**Structure:** `app.js` and `views/index.ejs`

**app.js**
```js
const express = require('express');
const app = express();
app.set('view engine', 'ejs');

app.get('/', (req, res) => {
  res.render('index', { name: 'Ravi', subjects: ['HTML', 'Node', 'React'] });
});

app.listen(3000, () => console.log('http://localhost:3000'));
```

**views/index.ejs**
```html
<h1>Hello, <%= name %>!</h1>
<ul>
  <% subjects.forEach(s => { %>
    <li><%= s %></li>
  <% }) %>
</ul>
```

## Run
```bash
node app.js
```

## Output
```
Hello, Ravi!
 • HTML
 • Node
 • React
```

## Result
Thus the ExpressJS program using the EJS templating engine was executed successfully.

---

# Experiment 2b

## Aim
To write a program in ExpressJS to work with form data.

## Description
Form data submitted using POST is read in Express using the built-in middleware `express.urlencoded()`. The values are available in `req.body`.

## Program (app.js)
```js
const express = require('express');
const app = express();
app.use(express.urlencoded({ extended: true }));

app.get('/', (req, res) => {
  res.send(`
    <form method="POST" action="/submit">
      Name: <input name="name"><br>
      Email: <input name="email"><br>
      <button>Submit</button>
    </form>`);
});

app.post('/submit', (req, res) => {
  res.send(`Received -> Name: ${req.body.name}, Email: ${req.body.email}`);
});

app.listen(3000, () => console.log('http://localhost:3000'));
```

## Run
```bash
node app.js
```

## Output
```
Form page:  Name: [ Ravi ]  Email: [ ravi@gmail.com ]  [Submit]

After submit:
Received -> Name: Ravi, Email: ravi@gmail.com
```

## Result
Thus the ExpressJS program to receive and display form data was executed successfully.

---

# Experiment 3a

## Aim
To write a program in ExpressJS for session management using cookies and sessions.

## Description
A cookie is small data stored in the browser (`cookie-parser`). A session stores user data on the server and identifies the user using a session ID cookie (`express-session`). Here a cookie is set/read and a session is used to count page visits.

## Program (app.js)
```js
const express = require('express');
const cookieParser = require('cookie-parser');
const session = require('express-session');
const app = express();

app.use(cookieParser());
app.use(session({ secret: 'mySecret', resave: false, saveUninitialized: true }));

app.get('/setcookie', (req, res) => {
  res.cookie('user', 'Ravi', { maxAge: 60000 });
  res.send('Cookie set');
});
app.get('/getcookie', (req, res) => res.send(`Cookie value: ${req.cookies.user}`));

app.get('/visit', (req, res) => {
  req.session.count = (req.session.count || 0) + 1;
  res.send(`You visited this page ${req.session.count} times`);
});

app.get('/destroy', (req, res) => {
  req.session.destroy();
  res.send('Session destroyed');
});

app.listen(3000, () => console.log('http://localhost:3000'));
```

## Run
```bash
node app.js
```

## Output
```
/setcookie  ->  Cookie set
/getcookie  ->  Cookie value: Ravi
/visit      ->  You visited this page 1 times
/visit      ->  You visited this page 2 times   (after refresh)
/destroy    ->  Session destroyed
```

## Result
Thus the program for session management using cookies and sessions was executed successfully.

---

# Experiment 3b

## Aim
To write a program in ExpressJS for user authentication.

## Description
Authentication verifies a user's identity. The user submits a username and password. If they match, a session flag `loggedIn` is stored. Protected routes check this flag and redirect to the login page if the user is not logged in.

## Program (app.js)
```js
const express = require('express');
const session = require('express-session');
const app = express();

app.use(express.urlencoded({ extended: true }));
app.use(session({ secret: 'authSecret', resave: false, saveUninitialized: false }));

const user = { username: 'admin', password: '1234' };

app.get('/login', (req, res) => {
  res.send(`
    <form method="POST" action="/login">
      Username: <input name="username"><br>
      Password: <input type="password" name="password"><br>
      <button>Login</button>
    </form>`);
});

app.post('/login', (req, res) => {
  const { username, password } = req.body;
  if (username === user.username && password === user.password) {
    req.session.loggedIn = true;
    res.redirect('/dashboard');
  } else res.send('Invalid credentials. <a href="/login">Try again</a>');
});

app.get('/dashboard', (req, res) => {
  if (!req.session.loggedIn) return res.redirect('/login');
  res.send('Welcome to Dashboard! <a href="/logout">Logout</a>');
});

app.get('/logout', (req, res) => req.session.destroy(() => res.redirect('/login')));

app.listen(3000, () => console.log('http://localhost:3000/login'));
```

## Run
```bash
node app.js
```

## Output
```
Valid login (admin / 1234)  ->  Welcome to Dashboard! Logout
Wrong password              ->  Invalid credentials. Try again
/dashboard without login    ->  Redirects to /login
```

## Result
Thus the ExpressJS program for user authentication using sessions was executed successfully.

---

# Experiment 4a

## Aim
To write a program to connect a MongoDB database using Mongoose and perform CRUD operations.

## Description
Mongoose is an ODM library for MongoDB and Node.js. A schema defines the structure of documents and a model is used to perform CRUD (Create, Read, Update, Delete) operations: `create()`, `find()`, `updateOne()`, `deleteOne()`.

## Program (crud.js)
```js
const mongoose = require('mongoose');

const Student = mongoose.model('Student', new mongoose.Schema({
  name: String,
  age: Number
}));

async function main() {
  await mongoose.connect('mongodb://127.0.0.1:27017/labdb');
  console.log('Connected to MongoDB');

  const s = await Student.create({ name: 'Ravi', age: 20 });          // CREATE
  console.log('Created:', s);

  console.log('All students:', await Student.find());                  // READ

  await Student.updateOne({ name: 'Ravi' }, { age: 21 });              // UPDATE
  console.log('Updated:', await Student.findOne({ name: 'Ravi' }));

  await Student.deleteOne({ name: 'Ravi' });                           // DELETE
  console.log('Deleted. Remaining:', await Student.find());

  await mongoose.disconnect();
}
main();
```

## Run
```bash
node crud.js
```

## Output
```
Connected to MongoDB
Created: { _id: ..., name: 'Ravi', age: 20 }
All students: [ { _id: ..., name: 'Ravi', age: 20 } ]
Updated: { _id: ..., name: 'Ravi', age: 21 }
Deleted. Remaining: []
```

## Result
Thus the program to connect to MongoDB using Mongoose and perform CRUD operations was executed successfully.

---

# Experiment 4b

## Aim
To write a program to develop a single page application using RESTful APIs.

## Description
A REST API uses HTTP methods (GET, POST, DELETE) to work with data. The Express server provides the API and stores tasks in MongoDB. A single HTML page uses `fetch()` to call the API and updates the list without reloading the page.

## Program
**Structure:** `server.js` and `public/index.html`

**server.js**
```js
const express = require('express');
const mongoose = require('mongoose');
const app = express();
app.use(express.json());
app.use(express.static('public'));

mongoose.connect('mongodb://127.0.0.1:27017/spadb');
const Task = mongoose.model('Task', new mongoose.Schema({ title: String }));

app.get('/api/tasks', async (req, res) => res.json(await Task.find()));
app.post('/api/tasks', async (req, res) => res.json(await Task.create(req.body)));
app.delete('/api/tasks/:id', async (req, res) => {
  await Task.findByIdAndDelete(req.params.id);
  res.json({ message: 'Deleted' });
});

app.listen(3000, () => console.log('http://localhost:3000'));
```

**public/index.html**
```html
<!DOCTYPE html>
<html>
<body>
  <h2>Task Manager (SPA)</h2>
  <input id="title" placeholder="New task">
  <button onclick="addTask()">Add</button>
  <ul id="list"></ul>

  <script>
    async function load() {
      const tasks = await (await fetch('/api/tasks')).json();
      document.getElementById('list').innerHTML = tasks.map(t =>
        `<li>${t.title} <button onclick="del('${t._id}')">X</button></li>`).join('');
    }
    async function addTask() {
      const title = document.getElementById('title').value;
      await fetch('/api/tasks', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ title })
      });
      document.getElementById('title').value = '';
      load();
    }
    async function del(id) {
      await fetch('/api/tasks/' + id, { method: 'DELETE' });
      load();
    }
    load();
  </script>
</body>
</html>
```

## Run
```bash
node server.js
```

## Output
```
Task Manager (SPA)
[ New task ] [Add]
 • Learn Express  [X]
 • Learn React    [X]
(Tasks are added/deleted without page reload)
```

## Result
Thus the single page application using RESTful APIs was developed and executed successfully.

---

# React Experiments (5–9)

**Run command for all React programs** (after replacing `src/App.jsx`):
```bash
npm run dev
```
Open `http://localhost:5173`

---

# Experiment 5a

## Aim
To write a ReactJS program for writing markup with JSX.

## Description
JSX (JavaScript XML) lets us write HTML-like markup inside JavaScript. JavaScript expressions are written inside `{ }`. Attributes use camelCase and inline styles are given as objects.

## Program (src/App.jsx)
```jsx
function App() {
  const name = 'Ravi';
  const style = { color: 'blue', textAlign: 'center' };

  return (
    <div>
      <h1 style={style}>Hello, {name}!</h1>
      <p>2 + 3 = {2 + 3}</p>
      <img src="https://react.dev/images/logo.svg" width="80" alt="logo" />
    </div>
  );
}
export default App;
```

## Output
```
        Hello, Ravi!        (blue, centered)
2 + 3 = 5
[React logo image]
```

## Result
Thus the ReactJS program using JSX markup was executed successfully.

---

# Experiment 5b

## Aim
To write a ReactJS program for creating and nesting components (function and class).

## Description
Components are reusable UI pieces. A function component is a JavaScript function returning JSX. A class component extends `React.Component` and has a `render()` method. Components can be nested inside other components.

## Program (src/App.jsx)
```jsx
import React from 'react';

function Header() {
  return <h2>Function Component: Header</h2>;
}

class Footer extends React.Component {
  render() {
    return <h2>Class Component: Footer</h2>;
  }
}

function App() {
  return (
    <div>
      <Header />
      <p>This is the main content.</p>
      <Footer />
    </div>
  );
}
export default App;
```

## Output
```
Function Component: Header
This is the main content.
Class Component: Footer
```

## Result
Thus the program for creating and nesting function and class components was executed successfully.

---

# Experiment 6a

## Aim
To write a ReactJS program to work with props and states.

## Description
Props are read-only data passed from a parent to a child component. State is data managed inside a component using the `useState` hook; when state changes, the component re-renders.

## Program (src/App.jsx)
```jsx
import { useState } from 'react';

function Greeting({ name }) {
  return <h3>Hello, {name}!</h3>;
}

function App() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <Greeting name="Ravi" />
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>Increase</button>
    </div>
  );
}
export default App;
```

## Output
```
Hello, Ravi!
Count: 0   [Increase]
(Count becomes 1, 2, 3 ... on each click)
```

## Result
Thus the program using props and states was executed successfully.

---

# Experiment 6b

## Aim
To write a ReactJS program for responding to events.

## Description
React handles events using camelCase attributes such as `onClick`, `onChange` and `onMouseOver`. The event handler is a function; the event object `e` gives access to values like `e.target.value`.

## Program (src/App.jsx)
```jsx
import { useState } from 'react';

function App() {
  const [text, setText] = useState('');
  const [msg, setMsg] = useState('');

  return (
    <div>
      <button onClick={() => setMsg('Button clicked!')}>Click Me</button>
      <br /><br />
      <input
        placeholder="Type here"
        onChange={(e) => setText(e.target.value)}
        onMouseOver={() => setMsg('Mouse over input')}
      />
      <p>Typed: {text}</p>
      <p>Event: {msg}</p>
    </div>
  );
}
export default App;
```

## Output
```
[Click Me]
[ Type here ]
Typed: hello
Event: Button clicked!
```

## Result
Thus the program for responding to events in React was executed successfully.

---

# Experiment 7a

## Aim
To write a ReactJS program for conditional rendering.

## Description
Conditional rendering displays different UI based on a condition. The ternary operator `condition ? A : B` or `&&` is used inside JSX.

## Program (src/App.jsx)
```jsx
import { useState } from 'react';

function App() {
  const [loggedIn, setLoggedIn] = useState(false);

  return (
    <div>
      {loggedIn ? <h2>Welcome back, User!</h2> : <h2>Please log in.</h2>}
      <button onClick={() => setLoggedIn(!loggedIn)}>
        {loggedIn ? 'Logout' : 'Login'}
      </button>
    </div>
  );
}
export default App;
```

## Output
```
Initially:     Please log in.         [Login]
After click:   Welcome back, User!    [Logout]
```

## Result
Thus the program for conditional rendering was executed successfully.

---

# Experiment 7b

## Aim
To write a ReactJS program for rendering lists.

## Description
Lists are rendered using the JavaScript `map()` method, which converts an array into JSX elements. Each item needs a unique `key` prop.

## Program (src/App.jsx)
```jsx
function App() {
  const fruits = ['Apple', 'Banana', 'Mango', 'Orange'];

  return (
    <div>
      <h2>Fruit List</h2>
      <ul>
        {fruits.map((fruit, index) => (
          <li key={index}>{fruit}</li>
        ))}
      </ul>
    </div>
  );
}
export default App;
```

## Output
```
Fruit List
 • Apple
 • Banana
 • Mango
 • Orange
```

## Result
Thus the program for rendering lists was executed successfully.

---

# Experiment 8a

## Aim
To write a ReactJS program for routing to different pages using React Router.

## Description
React Router enables navigation between pages in a single page application without reloading. `BrowserRouter` wraps the app, `Routes` and `Route` map paths to components, and `Link` creates navigation links.

## Program
Install: `npm install react-router-dom`

**src/main.jsx**
```jsx
import React from 'react';
import ReactDOM from 'react-dom/client';
import { BrowserRouter } from 'react-router-dom';
import App from './App.jsx';

ReactDOM.createRoot(document.getElementById('root')).render(
  <BrowserRouter>
    <App />
  </BrowserRouter>
);
```

**src/App.jsx**
```jsx
import { Routes, Route, Link } from 'react-router-dom';

const Home = () => <h2>Home Page</h2>;
const About = () => <h2>About Page</h2>;
const Contact = () => <h2>Contact Page</h2>;

function App() {
  return (
    <div>
      <nav>
        <Link to="/">Home</Link> | <Link to="/about">About</Link> | <Link to="/contact">Contact</Link>
      </nav>
      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/about" element={<About />} />
        <Route path="/contact" element={<Contact />} />
      </Routes>
    </div>
  );
}
export default App;
```

## Output
```
Home | About | Contact
Click "About"   ->  URL: /about    ->  About Page
Click "Contact" ->  URL: /contact  ->  Contact Page
```

## Result
Thus the program for routing between pages using React Router was executed successfully.

---

# Experiment 8b

## Aim
To write a ReactJS program for updating the screen.

## Description
React updates the screen automatically whenever state changes. Calling the state setter function re-renders the component and only the changed parts of the DOM are updated.

## Program (src/App.jsx)
```jsx
import { useState } from 'react';

function App() {
  const [name, setName] = useState('');
  const [time, setTime] = useState(new Date().toLocaleTimeString());

  return (
    <div>
      <input placeholder="Enter name" onChange={(e) => setName(e.target.value)} />
      <h3>Hello, {name}</h3>

      <p>Time: {time}</p>
      <button onClick={() => setTime(new Date().toLocaleTimeString())}>Update Time</button>
    </div>
  );
}
export default App;
```

## Output
```
[ Enter name ]   (typing "Ravi" updates the heading instantly)
Hello, Ravi
Time: 10:30:15 AM   [Update Time]   (click -> shows the new time)
```

## Result
Thus the program for updating the screen using state was executed successfully.

---

# Experiment 9a

## Aim
To write a ReactJS program to understand the importance of using hooks.

## Description
Hooks are special functions that let function components use state and lifecycle features. `useState` stores data and `useEffect` runs side effects (like updating the document title) when a value changes. Hooks avoid the need for class components.

## Program (src/App.jsx)
```jsx
import { useState, useEffect } from 'react';

function App() {
  const [count, setCount] = useState(0);

  useEffect(() => {
    document.title = `Count: ${count}`;
  }, [count]);

  return (
    <div>
      <p>You clicked {count} times</p>
      <button onClick={() => setCount(count + 1)}>Click</button>
    </div>
  );
}
export default App;
```

## Output
```
You clicked 0 times   [Click]
After 3 clicks:  "You clicked 3 times"  and browser tab title = "Count: 3"
```

## Result
Thus the program demonstrating the importance of hooks (useState and useEffect) was executed successfully.

---

# Experiment 9b

## Aim
To write a ReactJS program for sharing data between components.

## Description
Sibling components share data by "lifting state up": the state is kept in the common parent. The parent passes a setter function to one child (to send data) and the value to another child (to display it) using props.

## Program (src/App.jsx)
```jsx
import { useState } from 'react';

function Input({ onChange }) {
  return <input placeholder="Type name" onChange={(e) => onChange(e.target.value)} />;
}

function Display({ name }) {
  return <h3>Hello, {name}</h3>;
}

function App() {
  const [name, setName] = useState('');

  return (
    <div>
      <Input onChange={setName} />
      <Display name={name} />
    </div>
  );
}
export default App;
```

## Output
```
[ Type name ]    (typing "Ravi" in the Input component)
Hello, Ravi      (shown by the Display component)
```

## Result
Thus the program for sharing data between components using props and lifted state was executed successfully.

---

# Experiment 10a

## Aim
To write MongoDB queries to create and drop databases and collections.

## Description
MongoDB is a NoSQL database that stores data as documents in collections. `use` switches to (or creates) a database, `createCollection()` creates a collection, `drop()` deletes a collection and `dropDatabase()` deletes the current database.

## Queries
```js
use college
db.createCollection("students")
db.students.insertOne({ name: "Ravi", age: 20 })
show dbs
show collections
db.students.drop()
db.dropDatabase()
```

## Run
```bash
mongosh
```

## Output
```
> use college
switched to db college
> db.createCollection("students")
{ ok: 1 }
> show collections
students
> db.students.drop()
true
> db.dropDatabase()
{ ok: 1, dropped: 'college' }
```

## Result
Thus the MongoDB queries to create and drop databases and collections were executed successfully.

---

# Experiment 10b

## Aim
To write MongoDB queries to work with records using find(), limit(), sort(), createIndex() and aggregate().

## Description
`find()` retrieves documents, `limit()` restricts the number of results, `sort()` orders results (1 = ascending, -1 = descending), `createIndex()` creates an index for faster searching, and `aggregate()` processes data in stages (`$match`, `$group`) to compute results like count and average.

## Queries
```js
use college

db.students.insertMany([
  { name: "Ravi",  age: 20, dept: "CSE" },
  { name: "Anil",  age: 22, dept: "ECE" },
  { name: "Sita",  age: 21, dept: "CSE" },
  { name: "Kiran", age: 23, dept: "IT"  }
])

db.students.find()
db.students.find({ dept: "CSE" })
db.students.find().limit(2)
db.students.find().sort({ age: -1 })
db.students.createIndex({ name: 1 })
db.students.aggregate([
  { $group: { _id: "$dept", total: { $sum: 1 } } }
])
db.students.aggregate([
  { $match: { dept: "CSE" } },
  { $group: { _id: "$dept", avgAge: { $avg: "$age" } } }
])
```

## Run
```bash
mongosh
```

## Output
```
find({ dept: "CSE" })  ->  Ravi (20), Sita (21)
limit(2)               ->  Ravi, Anil
sort({ age: -1 })      ->  Kiran (23), Anil (22), Sita (21), Ravi (20)
createIndex            ->  name_1
aggregate (group)      ->  { _id: 'CSE', total: 2 }, { _id: 'ECE', total: 1 }, { _id: 'IT', total: 1 }
aggregate (avg)        ->  { _id: 'CSE', avgAge: 20.5 }
```

## Result
Thus the MongoDB queries using find(), limit(), sort(), createIndex() and aggregate() were executed successfully.
