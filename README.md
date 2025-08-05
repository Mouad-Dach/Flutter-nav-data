# 🎮 Flutter Tic Tac Toe Auth App

Une application mobile simple mais instructive basée sur Flutter pour le programme BDCC. Ce projet a débuté sous la forme d'une démonstration basique de navigation et d'animation, puis a évolué pour devenir un jeu de morpion protégé par un identifiant.

---

## ✨ Features Added

- 🔐 Écrans de connexion et d'inscription avec stockage local des identifiants à l'aide de SharedPreferences ;
- Connexion enregistrée : l'utilisateur reste connecté entre les sessions.
- 🔓 Fonctionnalité de déconnexion depuis l'écran de jeu.
- 🎯 Logique du jeu Tic Tac Toe : détecte le gagnant ou le match nul ;
- 🪄 Boîte de dialogue contextuelle des résultats : affiche le nom du gagnant ou « Égalité » ;
---

## 🖼️ Screenshots

<table>
  <tr>
    <td><img src="screenshots/Screenshot 2025-06-28 133022.png" width="200"/></td>
    <td><img src="screenshots/Screenshot 2025-06-28 133029.png" width="200"/></td>
    <td><img src="screenshots/Screenshot 2025-06-28 133051.png" width="200"/></td>
    <td><img src="screenshots/Screenshot 2025-06-28 133112.png" width="200"/></td>
  </tr>
  <tr>
    <td align="center"><b>Login</b></td>
    <td align="center"><b>Sign Up</b></td>
    <td align="center"><b>Account Created</b></td>
    <td align="center"><b>Wrong Credentials</b></td>
  </tr>
  <tr>
    <td><img src="screenshots/Screenshot 2025-06-28 133124.png" width="200"/></td>
    <td><img src="screenshots/Screenshot 2025-06-28 133139.png" width="200"/></td>
    <td><img src="screenshots/Screenshot 2025-06-28 133157.png" width="200"/></td>
  </tr>
  <tr>
    <td align="center"><b>Game Screen</b></td>
    <td align="center"><b>Winner Popup</b></td>
    <td align="center"><b>Draw Popup</b></td>
  </tr>
</table>

---

## 🚀 Getting Started

1. Install dependencies  
   ```bash
   flutter pub get
   ```

2. Run the app  
   ```bash
   flutter run
   ```

> ✅ Emulator or real device with Android SDK 34+ recommended

---

## 📁 Folder Structure

```
lib/
├── main.dart
├── screen/
    ├──login.screen.dart
    ├── signup.screen.dart
    └── tictactoe.screen.dart
```

---

## 👨‍💻 Author

**Mouad Dacheikh**  
