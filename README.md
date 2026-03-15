# 🎮 Hand Gesture Balloon Pop Game

<p align="center">

![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python)
![OpenCV](https://img.shields.io/badge/OpenCV-Computer%20Vision-green?logo=opencv)
![MediaPipe](https://img.shields.io/badge/MediaPipe-Hand%20Tracking-orange)
![Pygame](https://img.shields.io/badge/Pygame-Game%20Development-red)
![License](https://img.shields.io/badge/License-MIT-yellow)

</p>

---

# 🚀 Overview

**Hand Gesture Balloon Pop Game** is a computer-vision based interactive game where players pop balloons using **real-time hand tracking through a webcam**.

Instead of using a mouse or keyboard, the player controls the game using their **finger gesture**, detected through **MediaPipe hand landmark detection** and **OpenCV video processing**.

The project demonstrates how **AI powered gesture recognition can be integrated into real-time gaming applications** using Python.

---

# 🎮 Gameplay

🖐️ Your **index finger acts as the cursor**.
🎈 Touch balloons on the screen to pop them.

### Balloon Types

| Balloon         | Effect    |
| --------------- | --------- |
| 🔵 Blue Balloon | +10 Score |
| 🔴 Red Balloon  | -10 Score |

❤️ Missing too many balloons reduces your **health**.
💀 When health reaches **zero**, the game ends.

---

# ✨ Features

✅ Real-time **hand gesture tracking**
✅ **Webcam controlled gameplay**
✅ Smooth **balloon animations**
✅ **Score and health system**
✅ **Sound effects and background music**
✅ Interactive **menu system**
✅ Built using **Computer Vision + Game Development**

---

# 🧠 Technologies Used

| Technology    | Purpose                              |
| ------------- | ------------------------------------ |
| **Python**    | Core programming language            |
| **OpenCV**    | Webcam frame processing              |
| **MediaPipe** | Hand tracking and landmark detection |
| **Pygame**    | Game graphics, animations and sound  |
| **NumPy**     | Image and array processing           |

---

# 📂 Project Structure

```
Hand-Gesture-Balloon-Pop-Game
│
├── main.py
├── requirements.txt
├── README.md
│
├── images/
│   ├── bubble.png
│   ├── bubble_red.png
│   ├── bubble_burst.png
│   ├── bubble_burst_red.png
│   ├── heart.png
│   ├── back.png
│   └── other assets
│
├── music/
│   ├── GAMETHEME.mp3
│   ├── GAMERUNMUSIC.wav
│   ├── burst.wav
│   └── game-over.wav
```

---

# ⚙️ Installation

## 1️⃣ Clone the Repository

```bash
git clone https://github.com/yourusername/Hand-Gesture-Balloon-Pop-Game.git
```

---

## 2️⃣ Navigate to the Project Folder

```bash
cd Hand-Gesture-Balloon-Pop-Game
```

---

## 3️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

---

# ▶️ Run the Game

Start the game using:

```bash
python main.py
```

Make sure:

✔ Your **webcam is connected**
✔ All **images and music files exist in their folders**

---

# 🎯 How It Works

1️⃣ Webcam captures frames using **OpenCV**

2️⃣ Frames are processed using **MediaPipe Hand Tracking**

3️⃣ The **index finger tip landmark** is extracted

4️⃣ Finger coordinates are mapped to the **game screen**

5️⃣ When the finger touches a balloon → **collision detected**

6️⃣ Balloon pops and **score updates**

---

# 🧪 Concepts Demonstrated

This project demonstrates several important concepts:

* Computer Vision
* Hand Gesture Recognition
* Real-time Video Processing
* Human Computer Interaction
* Game Development using Python
* AI powered interactive systems

---

# 🚀 Future Improvements

Possible enhancements for this project:

✨ Difficulty levels
✨ Multiplayer support
✨ Gesture-based power-ups
✨ Score leaderboard
✨ Mobile or web version
✨ More balloon types

---

# 📸 Screenshots

You can add gameplay screenshots here.

Example:

```
screenshots/gameplay.png
```

---

# 🤝 Contributing

Contributions are welcome!

If you'd like to improve this project:

1️⃣ Fork the repository
2️⃣ Create a new branch
3️⃣ Make improvements
4️⃣ Submit a pull request

---

# 📜 License

This project is licensed under the **MIT License**.

You are free to use, modify and distribute this project.

---

# ⭐ Support

If you like this project:

⭐ Star the repository
🍴 Fork it
📢 Share it with others

---

# 👨‍💻 Author

**Kunal Singh**
