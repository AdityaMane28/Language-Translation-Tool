# Language Translation Tool

A web app that translates text between 14 languages, built with HTML, CSS and JavaScript in a single file.

## Features

- Choose source and target languages, and swap them in one click
- Translates with the MyMemory API (no key needed)
- Optional Microsoft Translator support using your own Azure key
- Copy the translation to the clipboard
- Text-to-speech for both the original and translated text
- Character counter (2000 limit) and Ctrl/Cmd + Enter shortcut
- Responsive layout with light and dark mode

## Supported languages

English, Hindi, Marathi, Bengali, Tamil, Telugu, Gujarati, Urdu, Spanish, French, German, Arabic, Japanese and Chinese (Simplified).

## Tech stack

- HTML5, CSS3, vanilla JavaScript
- Fetch API
- MyMemory Translation API and Microsoft Translator API
- Web Speech API and Clipboard API

## Getting started

1. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/<your-repo>.git
   ```
2. Open `translator.html` in a modern browser.
3. Keep an internet connection on, then enter text and click **Translate**.

No installation or build step is needed.

## Using Microsoft Translator (optional)

1. Create a Translator resource in the Azure portal.
2. In the app, open **Use Microsoft Translator (optional)**.
3. Enter your key and region.

Never commit your API key. For a public deployment, send requests through a backend server so the key stays private.

## How it works

1. The user enters text and selects two languages.
2. JavaScript sends the text to the translation API.
3. The API returns JSON containing the translation.
4. The app displays the result.

Long text is split into smaller parts for MyMemory, which limits the size of each request.

## Limitations

- Free API usage is subject to daily limits.
- Machine translation may contain errors.
- Text-to-speech voices depend on the browser and device.
- The source language must be selected manually.

## Privacy

Text you translate is sent to a third-party service, so avoid entering sensitive information.

## Future improvements

- Automatic language detection
- Voice input
- Translation history
