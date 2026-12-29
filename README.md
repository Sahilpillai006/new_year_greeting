# 🎆 Happy New Year 2027

An interactive New Year greeting website built with HTML, CSS and JavaScript. Enter your name and watch it become part of a personalised fireworks celebration.

🌐 **[Experience the Live Website](https://happy-new-year-2027-1f022.web.app/)**

## ✨ Features

- 🎇 Animated fireworks using HTML Canvas.
- 🌍 New Year wishes in 12 languages.
- 👤 Personalised greetings using visitor names.
- 🌃 Animated night cityscape.
- 🌊 Water reflection effects.
- ☁️ Firebase Firestore integration.
- 📊 Automatic visitor name and timestamp recording.
- 📱 Responsive layout for desktop and mobile.

## 🛠️ Built With

- HTML5
- CSS3
- JavaScript (ES Modules)
- HTML Canvas API
- Firebase Hosting
- Cloud Firestore

## 📂 Project Structure

```text
new_year_greeting/
│
├── newyear_site/
│   ├── public/
│   │   └── index.html
│   ├── firebase.json
│   └── .firebaserc
│
├── Happy_New_Year_2027_Firebase.html
│
└── README.md
```

## 🗄️ Visitor Database

The Firebase-integrated version records visitor submissions in Cloud Firestore.

**Collection:** `new_year_visitors`

Each document stores:

- `name`: Visitor's submitted name.
- `createdAt`: Server-generated submission timestamp.

Firestore security rules restrict public access to visitor records.

## 🚀 Hosting

Hosted using Firebase Hosting.

**Live URL:**  
https://happy-new-year-2027-1f022.web.app/

## 👨‍💻 Author

**Sahil Pillai**

A small New Year project built to share personalised wishes with friends and family.

---

🎆 **Happy New Year 2027!**
