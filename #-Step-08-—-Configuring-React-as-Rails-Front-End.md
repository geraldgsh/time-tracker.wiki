## Add NPM Packages

```
$ npm install react-live-clock moment

+ react-live-clock@4.0.5
+ moment@2.27.0
added 1436 packages from 668 contributors and audited 1441 packages in 73.925s

103 packages are looking for funding
  run `npm fund` for details

found 0 vulnerabilities
```


# Component Hierarchy

![](https://github.com/geraldgsh/time-tracker/blob/development/app/assets/images/Component-level1.jpg)

![](https://github.com/geraldgsh/time-tracker/blob/development/app/assets/images/Component-level2.jpg)


Configure Rails to use React on the front end of the application, instead of its template engine. Take advantage of React rendering to create a more visually appealing homepage.

Rails, with the help of the Webpacker gem, bundles all JavaScript code into packs. These can be found in the packs directory at `app/javascript/packs`. Link these packs in Rails views using the `javascript_pack_tag` helper, and link stylesheets imported into the packs using the `stylesheet_pack_tag` helper. To create an entry point to React environment, add one of these packs to application layout.

First, rename the `app/javascript/packs/hello_react.jsx` file to `app/javascript/packs/Index.jsx` and refine the code as below;

```jsx
./app/javascript/packs/Index.jsx

import React from 'react'
import ReactDOM from 'react-dom'
import App from './app';

document.addEventListener('DOMContentLoaded', () => {
  ReactDOM.render(
    <App />,
    document.body.appendChild(document.createElement('div')),
  )
})
```

Add the following lines of code at the end of the head tag in the application layout file;

```erb
./app/views/layouts/application.html.erb

<!DOCTYPE html>
<html>
  <head>
    <title>Time Tracker</title>
    <%= csrf_meta_tags %>
    <%= csp_meta_tag %>

    <%= stylesheet_link_tag 'application', media: 'all', 'data-turbolinks-track': 'reload' %>
    <%= javascript_pack_tag 'index', 'data-turbolinks-track': 'reload' %>
  </head>

  <body>
    <p class="notice"><%= notice %></p>
    <p class="alert"><%= alert %></p>
    <%= yield %>
  </body>
</html>
```

Adding the JavaScript pack('<%= javascript_pack_tag 'index', 'data-turbolinks-track': 'reload' %>') to application’s header makes all JavaScript code available and executes the code in Index.jsx file on the page whenever the app runs. Along with the JavaScript pack, you also added a meta viewport tag to control the dimensions and scaling of pages on your application.

Re-code the app to host home container;

```jsx
./app/javascript/packs/app.jsx

import React from 'react';
import Home from '../containers/home'

function App() {
  return (
    <>
      <Home />
    </>
  );
}

export default App;
```

### Home Container

Since entry file is loaded onto the page, create a React component for homepage. Start by creating a components directory in the app/javascript directory:

```
$ mkdir ~/time-tracker/app/javascript/components
```

The 'containers' (below) will house the component for the homepage, along with other React components in the application. The homepage will contain some text and a call to action button to Login or Signup.

Create a Home.jsx file in the components directory:

```js
app/javascript/containers/Home.jsx

import React from 'react';
import StatusBar from '../components/statusBar'
import UserInfo from '../components/userInfo'
import Clocking from '../components/clocking'

class Home extends React.Component {
  render() {
    return (
      <>
        <div className="columns full-height">
          <div className="column">
            {''}
          </div>
          <div className="column">
            <div className="container app-content mt-6 pl-3 pr-3">
              <div className="rows">
                <StatusBar />
                <UserInfo />
                <Clocking />
              </div>
            </div>
          </div>
          <div className="column">
            {''}
          </div>
        </div>
      </>
    );
  }
}

export default Home;
```

### Status Bar Component

Create the following file;

```js
app/javascript/components/statusBar.jsx

import React from 'react';
import Clock from 'react-live-clock';
import { FontAwesomeIcon } from '@fortawesome/react-fontawesome';
import { faBatteryFull, faWifi, faSignal } from "@fortawesome/free-solid-svg-icons";
import { config, library } from '@fortawesome/fontawesome-svg-core';
import { fab } from '@fortawesome/free-brands-svg-icons';

config.autoAddCss = false;
library.add(fab);

function StatusBar() {
  return (
    <div className="row">
      <div className="columns">
        <div className="column live-clock">
          <Clock />
        </div>
        <div className="column indicator has-text-right">
          <i><FontAwesomeIcon icon={faSignal} width="18" /></i>
          <i><FontAwesomeIcon icon={faWifi} width="18" /></i>
          <i><FontAwesomeIcon icon={faBatteryFull} width="18" /></i>
        </div>
      </div>
    </div>
  );
}

export default StatusBar;
```

### User Info component

Create the following file;

```jsx
app/javascript/components/userInfo.jsx

import React, { useEffect, useState } from 'react';
import axios from 'axios';

function UserInfo() {
  const [user, setUser] = useState([]);
  useEffect(() => {
    axios(`http://localhost:3000/api/v1/users`)
      .then(response => {
        setUser(response.data.data[0]);
      })
      .catch(error => {
        console.log(error.response);
      });
  }, []);
  return (
    <div className="row mt-6">
      <div className="columns">
        <div className="column">
          <h1 className="is-4 role">{user.role}</h1>
          <p className="name">{user.name}</p>
        </div>
      </div>
    </div>
    );
  }

  export default UserInfo;
```

### Clocking component

Create the following file;

```jsx
import React, { useState, useEffect } from 'react';
import axios from 'axios';
import moment from "moment";

function Clocking() {
  const initialState = {
    clockIn: '-',
    clockOut: '-',
  }
  const [clocked, setClocked] = useState(false);
  const [clock, setClock] = useState(initialState);
  const [error, setError] = useState(null)

  const handleClick = () => {
    setClocked(!clocked);
  }

  function clickIn() {
    if (clock.clockOut != '-') {
      setClock({clockOut: '-'})
    }
    setClock(prevState => ({
      ...prevState,
      clockIn: moment(new Date()).format("LT").toString()
    }));
  }

  function clickOut() {
    setClock(previousState => ({
      ...previousState,
      clockOut: moment(new Date()).format("LT").toString()
    }));
  }

  useEffect(() => {
    console.log("clockOut:" + clock.clockIn, "clockOut:" + clock.clockOut)
    if (clock.clockIn != '-' && clock.clockOut != '-') {
      const clockin = clock.clockIn;
      const clockout = clock.clockOut;
      setTimeout(() => { 
        axios.post('/api/v1/clocks', {clockin, clockout})
        .then((response) => console.log(response.data))
        .catch(err => {setError(err.response.statusText);})
      }, 1000);
    }    
  }, [clock.clockOut, error]);

  const clockedin = (
    <div className="row mt-3">
      <button className="button is-success is-fullwidth" onClick={clickIn}>Clock-in</button>
    </div>
  )

  const clockedout = (
    <div className="row mt-3">
      <button className="button is-danger is-fullwidth" onClick={clickOut}>Clock-out</button>
    </div>
  )
  return (
    <>
      <div className="row mt-5">
        <div className="columns">
          <div className="column clocks">
            <h1 className="is-6">Clock in</h1>
            <p className="time">{clock.clockIn}</p>
          </div>
          <div className="column clocks">
            <h1 className="is-6">Clock out</h1>
            <p className="time">{clock.clockOut}</p>
          </div>
        </div>
      </div>
      <div onClick={handleClick}>
        {clocked ? clockedout : clockedin}
      </div>
      <div className="has-text-danger">
        {error ? error : null}
      </div>
    </>
    );
  }

  export default Clocking;
```

### Add CSS styles;

```css
app/assets/stylesheets/custom.css.scss

@import 'bulma/bulma';
@import url('https://fonts.googleapis.com/css?family=Roboto&display=swap');

body {
  background-color: hsl(0, 0%, 90%);
  height: 100%;
}

.app-content {
  background-color: white;
  height: 812px;
  width: 375px;
}

.clock {
  height: 26px;
  left: 0%;
  right: 0%;
  top: calc(50% - 26px / 2 - 14px);
  font-family: Roboto;
  font-style: normal;
  font-weight: normal;
  font-size: 16px;
  line-height: 26px;
}

.full-height {
  height: 100vh;
}

i {
  color: hsl(0, 0%, 0%);
  padding: 3px;
}

.indicator {
  top: calc(50% - 16px / 2 + 0.5px);
}

.live-clock {
  width: 54px;
  height: 16px;
  left: 0;
  top: calc(50% - 16px / 2 + 0.5px);
  font-family: Roboto;
  font-style: normal;
  font-weight: 900;
  font-size: 14px;
  line-height: 16px;
  text-align: left;
  letter-spacing: -0.28px;
  color: hsl(0, 0%, 0%);
}

.name-role {
  width: 71px;
  height: 54px;
  left: 16px;
  top: 80px;
}

.role {
  height: 36px;
  left: 0%;
  right: 0%;
  top: calc(50% - 36px / 2 - 9px); 
  font-family: Roboto;
  font-style: normal;
  font-weight: bold;
  font-size: 22px;
  line-height: 36px;
  color: hsl(0, 0%, 47%);
}

.name {
  height: 24px;
  left: 0%;
  right: 49.3%;
  top: calc(50% - 24px / 2 + 15px);
  font-family: Roboto;
  font-style: normal;
  font-weight: bold;
  font-size: 16px;
  line-height: 24px;
  color: hsl(0, 0%, 47%);
}

.time {
  font-family: Roboto;
  font-style: normal;
  font-weight: bold;
  font-size: 24px;
  line-height: 24px;
}
```
