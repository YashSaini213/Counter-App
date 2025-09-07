# Counter App

A simple Counter Web App built with HTML, CSS, and JavaScript.  
This app allows the user to increment and decrement a displayed counter value by clicking the buttons.

---

## ✅ Features
- Increment the counter by 1
- Decrement the counter by 1
- Displays the current counter value

---

## ⚡ How It Works
- Uses **JavaScript DOM manipulation** to update the counter value dynamically.
- The counter value is displayed in an HTML element with id `counter`.
- Two functions control the counter:
    - `increment()`: Increases the value by 1.
    - `decrement()`: Decreases the value by 1.

---

## ⚙️ Sample Code Snippet
```js
const countValue = document.querySelector('#counter');

const increment = () => {
    let value = parseInt(countValue.innerText);
    value = value + 1;
    countValue.innerText = value;
};

const decrement = () => {
    let value = parseInt(countValue.innerText);
    value = value - 1;
    countValue.innerText = value;
};
