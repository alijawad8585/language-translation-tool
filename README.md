# Language Translation Tool

A simple and user-friendly web application that allows users to translate text from one language to another using a translation API.

## 📌 Project Overview

The **Language Translation Tool** is designed to help users translate text between different languages. The user can enter text, select the source language, select the target language, and get the translated result on the screen.

This project uses a translation API such as **Google Translate API** or **Microsoft Translator API** to process the translation.

## ✨ Features

* Enter text for translation
* Select source language
* Select target language
* Translate text using an API
* Display translated text clearly
* Copy translated text
* Optional text-to-speech feature
* Simple and responsive user interface

## 🛠️ Technologies Used

* HTML
* CSS
* JavaScript
* React.js / Next.js
* Translation API
* Tailwind CSS

## 🚀 How It Works

1. User enters text in the input box.
2. User selects the source language.
3. User selects the target language.
4. User clicks the **Translate** button.
5. The app sends the text to the translation API.
6. The API translates the text.
7. The translated text is displayed on the screen.

## 📂 Project Structure

```text
language-translation-tool/
│
├── app/
│   ├── page.tsx
│   └── api/
│       └── translate/
│           └── route.ts
│
├── components/
│   ├── LanguageSelector.tsx
│   ├── TextAreaInput.tsx
│   └── TranslationOutput.tsx
│
├── lib/
│   └── translate.ts
│
├── public/
│
├── .env.local
├── package.json
└── README.md
```

## 🔐 Environment Variables

Create a `.env.local` file in the root folder and add your API key.

Example:

```env
TRANSLATOR_API_KEY=your_api_key_here
TRANSLATOR_REGION=your_region_here
TRANSLATOR_ENDPOINT=your_api_endpoint_here
```

Do not share your API key publicly.

## ▶️ Installation and Setup

Clone the repository:

```bash
git clone https://github.com/your-username/language-translation-tool.git
```

Go to the project folder:

```bash
cd language-translation-tool
```

Install dependencies:

```bash
npm install
```

Run the development server:

```bash
npm run dev
```

Open the app in your browser:

```text
http://localhost:3000
```

## 📱 User Interface

The app contains:

* Text input area
* Source language dropdown
* Target language dropdown
* Translate button
* Translated output box
* Copy button
* Optional speak button

## ✅ Example

Input text:

```text
Hello, how are you?
```

Source language:

```text
English
```

Target language:

```text
Urdu
```

Output:

```text
ہیلو، آپ کیسے ہیں؟
```

## 🎯 Purpose of the Project

The purpose of this project is to practice:

* Frontend development
* API integration
* User input handling
* Error handling
* Responsive UI design
* Working with external APIs

## 🔮 Future Improvements

* Add voice input
* Add text-to-speech
* Add language auto-detection
* Add translation history
* Add dark mode
* Add download translated text option
* Improve UI design

## 👨‍💻 Author

**Ali Jawad**

## 📄 License

This project is open-source and available for learning and practice purposes.
