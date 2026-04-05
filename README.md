# 🛠️ React Debugging with React Developer Tools

## 📌 Project Overview

This project demonstrates how to **debug a React application** using the powerful **React Developer Tools**.

The application is a simple multi-component React app that includes:

* State management
* Props passing between components
* Conditional rendering

The main goal is to **identify and fix issues** such as incorrect state values, missing props, and unexpected component behavior.

---

## 🎯 Objectives

* Set up and run a React application
* Install and use React Developer Tools
* Inspect the component tree
* Identify bugs in state and props
* Debug and fix issues effectively
* Verify that the application works correctly after fixes

---

## ⚙️ Setup Instructions

### 1. Create the React App

```bash
npx create-react-app debug-app
cd debug-app
npm start
```

---

### 2. Install React Developer Tools

Install the browser extension:

* Chrome: Search for **React Developer Tools** in Chrome Web Store
* Firefox: Available in Firefox Add-ons

After installation:

* Open your app in the browser
* Right-click → Inspect → Go to **⚛️ Components tab**

---

## 🧩 Application Structure

```bash
debug-app/
│
├── src/
│   ├── App.js
│   ├── components/
│   │   ├── Profile.js
│   │   ├── Header.js
│   │   └── Footer.js
│   └── App.css
│
└── package.json
```

---

## 🔍 Debugging Process

### Step 1: Inspect Component Tree

* Open React Developer Tools
* Navigate to the **Components tab**
* Observe the hierarchy:

  * `App`
  * `Header`
  * `Profile`
  * `Footer`

📌 This helps understand how data flows between components.

---

### Step 2: Check State Values

* Click on the `App` component
* Inspect its **state**

Example issue found:

```js
shows: "false"
```

❌ Problem: Value is a string instead of boolean
✅ Fix:

```js
shows: false
```

---

### Step 3: Verify Props Passing

* Select child components (e.g., `Profile`)
* Check the **props panel**

Example issue:

```js
<Profile name={undefined} />
```

❌ Problem: Missing or incorrectly passed prop
✅ Fix:

```js
<Profile name={this.state.fullName} />
```

---

### Step 4: Identify UI Issues

Observed behavior:

* Profile not rendering when button clicked

Using DevTools:

* Checked `shows` state → not updating correctly

Fix:

```js
this.setState((prevState) => ({
  shows: !prevState.shows
}));
```

---

### Step 5: Debug Lifecycle Behavior

Issue:

* Timer not updating or causing memory leaks

Using DevTools:

* Observed component re-renders and state updates

Fix:

```js
componentDidMount() {
  this.interval = setInterval(() => {
    this.setState((prev) => ({
      timeElapsed: prev.timeElapsed + 1
    }));
  }, 1000);
}

componentWillUnmount() {
  clearInterval(this.interval);
}
```

---

### Step 6: Use Highlight Updates Feature

* Enabled **"Highlight updates"** in React DevTools
* Observed which components re-render

📌 Helped detect unnecessary re-renders and confirm fixes

---

## 🛠️ Issues Identified & Fixes

| Issue               | Cause                      | Solution                     |
| ------------------- | -------------------------- | ---------------------------- |
| Profile not showing | `shows` was incorrect type | Changed to boolean           |
| Props undefined     | Incorrect prop passing     | Passed correct state values  |
| Timer not working   | Missing lifecycle logic    | Added `componentDidMount`    |
| Memory leak risk    | Interval not cleared       | Added `componentWillUnmount` |

---

## ✅ Verification

After fixing the issues:

* ✔ Profile toggles correctly
* ✔ Props are passed properly
* ✔ Timer updates every second
* ✔ No console errors
* ✔ No memory leaks
* ✔ Components render as expected

---

## 🧠 Key Learnings

* How to inspect **state and props in real time**
* Understanding **component hierarchy**
* Debugging **React lifecycle issues**
* Identifying **common React mistakes**
* Using DevTools for **efficient troubleshooting**

---

## 🧪 Testing the Application

Run the app:

```bash
npm start
```

Then:

* Open DevTools
* Inspect components
* Toggle profile button
* Observe state changes live

---

## 📌 Best Practices

* Always use correct data types in state
* Pass props clearly and consistently
* Clean up side effects (intervals, listeners)
* Use DevTools regularly during development

---

## 🚀 Conclusion

React Developer Tools is an essential utility for debugging React applications.
It provides deep insight into component structure, state, and props, making it easier to identify and fix issues efficiently.

---

## 👨‍💻 Author

**Aboje Ebute**
Frontend / Full Stack Developer

---

## 📜 License

This project is for educational purposes.
