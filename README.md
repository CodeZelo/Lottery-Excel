# 🎯 Excel Random Draw App (SheetJS)

A simple web application that allows you to upload an Excel file and randomly pick a winner from a list of names using **SheetJS** and vanilla JavaScript.

[Demo](https://codezelo.github.io/Lottery-Excel/)

![تطبيق عملي قرعة عشوائية](/screenshots//تطبيق%20عملي%20قرعة%20عشوائية.png "تطبيق عملي قرعة عشوائية")

[watch video tutorial](https://youtu.be/-s0_UHejREs)

## 🚀 Features

- Upload Excel file (.xlsx)
- Read data directly in the browser
- Extract names from the sheet
- Randomly pick a winner
- Display winner information
- Trigger a celebration animation 🎉
- Fully client-side (No backend required)

---

## 🛠 Technologies Used

- HTML
- CSS
- JavaScript
- [SheetJS (xlsx library)](https://sheetjs.com/)

---

## 📂 How It Works

1. The user uploads an Excel file.
2. SheetJS reads the file inside the browser.
3. The app extracts the list of names.
4. When the draw button is clicked:
   - A random name is selected.
   - The winner's data is displayed.
   - A celebration function is triggered.

---

## 🧠 Core Function: `pickWinner`

The `pickWinner` function is responsible for selecting a random winner from the loaded list of names.

### What it does:

- Selects a random index from the names array
- Retrieves the winner’s data
- Displays the winner information on the screen
- Calls the celebration function 🎉

## 🎉 Celebration Function

After selecting the winner, a celebration animation or effect is triggered to enhance the user experience.

You can customize it using:

- Confetti libraries
- CSS animations
- Sound effects
- Countdown effects

---

## 📌 Use Cases

- Giveaways
- Student draws
- Contest winners
- Raffles
- Event prize selections

---

## 📄 License

This project is open-source and free to use for educational and personal purposes.
