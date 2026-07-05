# 🐱 Nyan-Cororin (にゃんコロリン)

🚀 **ゲームを遊ぶ (Play Live):** [https://nyan-cororin-game-app.web.app](https://nyan-cororin-game-app.web.app)

<details>
<summary>🇯🇵 日本語のドキュメントを表示 (Click to expand)</summary>

# 🐱 にゃんコロリン 🐾 傾けて転がす肉球マーブルアドベンチャー

Wii『コロリンパ』風の3DCG物理アクションゲームです。
スマホを傾けて猫だんごを転がし、上にシュッと振ってジャンプさせながらゴールを目指します。
全10ステージ（BGM個別）・プレイアブル猫8体を収録！

---

## 🚀 ゲームを遊ぶ

インターネット上で今すぐ遊べます：
👉 **[https://nyan-cororin-game-app.web.app](https://nyan-cororin-game-app.web.app)**

---

## 🎮 構成

*   `public/index.html` — ゲーム本体（HTML/CSS/JS すべて内包。Three.js / Cannon.js はCDN読み込み）
*   `firebase.json` — Firebase Hosting 設定ファイル

---

## 🕹️ 操作方法

*   **キーボード（PC）**:
    *   **移動**: `WASD` または `矢印キー`
    *   **ジャンプ**: `スペースキー`
*   **スマートフォン（センサー対応）**:
    *   **移動**: スマホ本体を前後左右に傾けます。
    *   **ジャンプ**: スマホを上にシュッと振るか、画面右下の「ジャンプ」ボタンを押します。

---

## ⚠️ 注意事項

*   スマホの傾き・シェイクセンサー（DeviceOrientation / DeviceMotion）は、**HTTPS（安全な接続）または localhost のみ**で動作します。
*   iOS 13以降では、ゲーム開始時に表示される「センサーをオンにして はじめる」ボタンからセンサー使用を許可してください。
*   パソコンのブラウザやセンサー非対応の環境では、キーボードや画面上のボタンで操作が可能です。

</details>

<details>
<summary>🇺🇸 Show English Document (Click to expand)</summary>

# 🐱 Nyan-Cororin 🐾 Paw Tilt Marble Adventure

A 3D physics-based action game inspired by Wii's *Kororinpa*.
Tilt your phone to roll the cute round cat, and flick it upwards to jump!
Includes 10 unique stages (with individual BGMs) and 8 playable cats.

---

## 🚀 Play Live

Play the game now on your browser:
👉 **[https://nyan-cororin-game-app.web.app](https://nyan-cororin-game-app.web.app)**

---

## 🎮 File Structure

*   `public/index.html` — The core game file (includes HTML, CSS, and JS. Three.js / Cannon.js are loaded via CDN).
*   `firebase.json` — Firebase Hosting configuration file.

---

## 🕹️ Controls

*   **Keyboard (PC)**:
    *   **Move**: `WASD` or `Arrow Keys`
    *   **Jump**: `Spacebar`
*   **Smartphone (Sensor Controls)**:
    *   **Move**: Tilt your device front/back/left/right.
    *   **Jump**: Flick your phone upwards or tap the "Jump" button on the bottom-right of the screen.

---

## ⚠️ Important Notes

*   Tilt & Shake sensors (DeviceOrientation / DeviceMotion) only work on **HTTPS or localhost**.
*   On iOS 13+, please allow sensor access by tapping the "センサーをオンにして はじめる" (Enable Sensors & Start) button at the start screen.
*   On PC or devices without sensors, you can play using your keyboard or the on-screen jump button.

</details>
