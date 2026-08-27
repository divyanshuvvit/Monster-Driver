# 🎮 Monster Driver

A browser-based driving game built with **HTML, CSS, and JavaScript**, developed as a hands-on project to combine game development with cloud deployment on AWS.

## 🚀 Live Demo

Play and test the game:

**https://d2ujl6k0bwpqo4.cloudfront.net/**

The game is deployed using **Amazon S3** and delivered globally through **Amazon CloudFront** with HTTPS.

---

## 📌 About the Project

**Monster Driver** is an interactive browser game where players control a monster vehicle and navigate the game environment.

The project was developed locally and then deployed to AWS to make it publicly accessible from both desktop and mobile browsers.

This project helped me gain practical experience in:

* Front-end game development
* JavaScript-based game logic
* Git and GitHub
* Amazon S3
* S3 Static Website Hosting
* Amazon CloudFront
* HTTPS-based content delivery
* Cloud deployment

---

## 🛠️ Technologies Used

### Frontend

* HTML5
* CSS3
* JavaScript

### Cloud & Deployment

* Amazon S3
* Amazon CloudFront
* S3 Static Website Hosting

### Version Control

* Git
* GitHub

---

## ☁️ AWS Architecture

The game follows this deployment flow:

```text
Local Development
       ↓
     GitHub
       ↓
   Amazon S3
       ↓
 Static Website
       ↓
 Amazon CloudFront
       ↓
      HTTPS
       ↓
 Mobile / Desktop Users
```

### Amazon S3

The game files are stored in an S3 bucket.

```text
monsterdrive-dk
└── monster-driver
    └── index.html
```

S3 is used as the storage and static website hosting layer.

### Amazon CloudFront

CloudFront is used as the content delivery layer in front of S3.

Benefits include:

* HTTPS access
* Global content delivery
* Improved loading performance
* Caching of static content
* Better experience for users in different locations

---

## 📂 Project Structure

```text
monster-driver/
│
├── index.html
├── README.md
└── LICENSE
```

> Additional assets and files may be included depending on the current version of the game.

---

## 💻 Run Locally

You can run the game locally without AWS.

### Option 1 — Open directly

Clone the repository:

```bash
git clone https://github.com/divyanshuvvit/Monster-Driver.git
```

Move into the project:

```bash
cd Monster-Driver
```

Open:

```text
index.html
```

in your browser.

### Option 2 — VS Code

1. Clone or download the repository.
2. Open the project in **Visual Studio Code**.
3. Open `index.html`.
4. Run it using a local development server such as **Live Server**.

---

## 🌐 Deployment

The project was deployed to AWS using the following process:

1. Created an Amazon S3 bucket.
2. Uploaded the game files.
3. Configured S3 Static Website Hosting.
4. Configured public read access for the game files.
5. Created an Amazon CloudFront distribution.
6. Connected CloudFront with the S3 website endpoint.
7. Configured the default root object.
8. Tested the game using the CloudFront HTTPS URL.

### Production URL

```text
https://d2ujl6k0bwpqo4.cloudfront.net/
```

---

## 📱 Browser Compatibility

The game is designed to be accessible through modern web browsers on:

* 💻 Windows
* 💻 macOS
* 📱 Android
* 📱 iOS

Performance may vary depending on the device, browser, and network connection.

---

## 🎯 Future Improvements

Possible future improvements include:

* Improved mobile controls
* Additional levels
* More vehicles and obstacles
* Sound effects and background music
* Score and leaderboard system
* Improved animations
* Multiplayer functionality
* More advanced game physics
* Custom domain name
* Automated deployment using CI/CD

---

## 🤝 Feedback

If you play the game, feedback is welcome.

You can share suggestions regarding:

* Gameplay
* Controls
* UI/UX
* Performance
* Mobile experience
* Bugs
* New features

---

## 👨‍💻 Author

**Divyanshu Kumar**

GitHub:
https://github.com/divyanshuvvit

---

## 📄 License

This project is licensed under the **MIT License**.

See the [LICENSE](LICENSE) file for details.
