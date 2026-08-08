# 🗳️ Voting Eligibility Checker | JavaScript Logic Practice

## 📌 Description
This repository contains a neat and lightweight JavaScript practice script that determines a user's eligibility to vote. It prompts the user for their age, enforces strict data type parsing, and evaluates the age parameter against the standard legal voting age limit.

---

## ⚡ Key Programming Concepts Applied
* 💬 **Dynamic Prompting:** Gathering the user's real-time input using the `prompt()` method.
* 🔢 **Integer Parsing:** Wrapping the raw string response inside the `Number()` constructor to run safe numerical checks.
* 🔀 **Binary Conditionals:** Implementing a clean `if-else` setup to handle exactly two logical pathways.
* 📟 **Console Outputs:** Outputting clean, clear logs to help users easily identify their status.

---

## 💻 Source Code

Here is the exact source code stored in this repository:

```javascript
let age = Number(prompt("Enter Your Age to give vote"));

if(age >= 18){
    console.log("You are eligible to give vote");
}
else{
    console.log("You are not eligible to give vote");
}
```

---

## 📊 Decision Tree Grid

The execution path depends entirely on the mathematical evaluation of the threshold value:

| Input Condition Check | Logical Interpretation | Printed Console Output |
| :--- | :--- | :--- |
| ✅ **`age >= 18`** | User is 18 years old or older | `"You are eligible to give vote"` |
| ❌ **`age < 18`** | User is under 18 years old | `"You are not eligible to give vote"` |

---

## 🖥️ Expected Console Run Examples

When tested inside a standard web runtime environment:

1. **Scenario A (User inputs `24`):**
   ```text
   You are eligible to give vote
   ```
2. **Scenario B (User inputs `15`):**
   ```text
   You are not eligible to give vote
   ```

---

## 🚀 Step-by-Step Run Guide

1. Because the script calls the global browser `prompt()` window, it **must run inside a browser environment**.
2. Launch any active browser page.
3. Access your developer dashboard console by hitting `F12` (or Right-Click ➡️ **Inspect**).
4. Jump straight onto the **Console** sub-tab layout.
5. Paste this entire code block into the executable console line and press **Enter**.
6. Enter an age value into the dialogue prompt field to test your conditional states!

---
<p align="center">
  🚀 <i>Every basic script lays down the perfect foundation for future full-stack architecture! Keep up the practice.</i>
</p>

## ✍️ Author
- GitHub: [SairaBano55](https://github.com/SairaBano55)
