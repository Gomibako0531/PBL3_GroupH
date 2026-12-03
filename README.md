# Smart Re-Identification System for Stray Cats Post-TNR Program

**TNR（捕獲・不妊去勢手術・元の場所へ戻す活動）後の地域猫に対する重複した医療処置を防ぐため、画像認識AIによる個体識別と医療履歴管理を組み合わせたモバイル＆Web支援システムです。**

*A mobile and web application integrated with an AI-based cat re-identification system to prevent redundant medical treatments of stray cats following Trap-Neuter-Return (TNR) programs.*

---

## デモ・スクリーンショット / Demo & Screenshots

<!-- モバイルアプリの画面や識別結果のスクリーンショット、または発表ポスター画像をここに配置してください -->
<!-- Place your mobile app screenshots, identification UI, or presentation poster here -->
- [プロジェクトドキュメントサイト / Project Documentation Website](https://xknt21.github.io/)

---

## 概要 / Overview

**日本語：**
大学の15週間にわたるPBL（Project-Based Learning）の授業にて制作した、地域猫の個体識別およびTNR活動支援システムです。関西圏のボランティア・動物病院・TNR推進団体を対象に、撮影した猫の顔画像からYOLOによる顔検出とSiamese Network（EfficientNetB3バックボーン）を用いた128次元特徴量抽出を行い、既存データベースとのユークリッド距離比較によって個体識別と医療履歴の照会を実現します。

**English:**
Developed as part of a 15-week university Project-Based Learning (PBL) course, this system supports volunteers, animal hospitals, and TNR organizations—particularly in the Kansai region of Japan—in tracking stray cats. When a user captures or uploads a cat photo, the backend detects and crops the face using YOLO, extracts a 128-dimensional embedding via a Siamese neural network (EfficientNetB3 backbone), and matches it against registered cats using Euclidean distance to retrieve medical histories.

---

## 課題 / Problem Statement

**日本語：**
- TNR活動において、すでに保護・不妊去勢手術やワクチン接種を終えた地域猫が誤って再捕獲され、不要な通院や重複した医療処置が行われるケースがある。
- ボランティア、動物病院、管理団体の間で、個体情報や処置履歴がリアルタイムに共有されにくい。
- 外見が似た猫の個体識別を目視や属人的な記憶に頼ることは難しく、データベースの重複登録や誤認を招きやすい。

**English:**
- **Redundant captures and medical procedures:** Stray cats that have already undergone TNR or vaccinations are sometimes recaptured unnecessarily due to a lack of instant identification.
- **Fragmented information sharing:** Caretakers, volunteers, and animal hospitals lack a unified platform to view and update medical histories in real time.
- **Difficulty of visual identification:** Distinguishing similar-looking stray cats manually is error-prone and leads to duplicate database entries without automated verification.

---

## 主な機能 / Key Features

**日本語：**
- **AI猫個体識別（Cat Re-Identification）**
  - スマートフォンカメラまたはギャラリーからアップロードした画像をYOLOで顔検出・切り出しし、Siamese Networkで特徴量を抽出して一致度（信頼度スコア）とともに識別結果を表示。
  - データベース汚染を防ぐため自動登録を禁止し、未登録個体に対しては管理者承認制の登録フローへ案内。
- **医療履歴・個体プロフィール管理**
  - 年齢・性別・ワクチン接種歴・不妊去勢手術などの処置履歴やステータス（「手術済」「治療中」「リリース済」など）を閲覧・更新。
- **ロールベースアカウント・管理機能**
  - ボランティア・動物病院・管理者の3権限に応じたアクセス制御、APIキー認証による管理エンドポイント保護、識別統計ダッシュボード・監査ログ機能を搭載。

**English:**
- **AI-Based Cat Re-Identification**
  - Detects and crops cat faces via YOLO from camera captures or uploaded photos, extracts 128-D embeddings with a Siamese network, and returns match results with confidence scores.
  - Enforces a strict no-auto-registration policy—guiding users to an admin-approved registration workflow when no match is found to preserve database integrity.
- **Medical Record & Profile Management**
  - View and update cat profiles including age, gender, vaccination status, surgical logs, and status tags (e.g., neutered, under treatment, released).
- **Role-Based Access & Admin Analytics**
  - Supports Volunteers, Animal Hospitals, and Administrators with role-based permissions, API-key-protected admin endpoints, activity audit logs, and match analytics dashboards.

---

## 使用技術 / Tech Stack

- **Frontend (Mobile App):** React Native, Expo (`expo-camera`, `expo-image-picker`)
- **Backend & Web Interface:** Python, Flask
- **AI / Machine Learning:** TensorFlow / Keras (Siamese Network with EfficientNetB3 / VGG16 / MobileNetV2), Ultralytics YOLO, OpenCV
- **Data Analysis & Visualization:** NumPy, Pandas, Matplotlib, scikit-learn
