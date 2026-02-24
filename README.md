# 🌏 Multi-Language Translator

A sleek, browser-based language translation app built with **deep-translator** and **Gradio**. Developed as part of **CodeAlpha Task 1**.

---

## 📌 Overview

This app allows users to instantly translate text between 14 languages using the **Google Translate API** (via the `deep-translator` wrapper). It features a clean Monochrome-themed Gradio interface with dropdown language selectors, a large text input area, and real-time translation on button click or Enter key press.

---

## ✨ Features

- Supports **14 languages** including Arabic, Urdu, Japanese, Chinese, and more
- Powered by **Google Translate** under the hood via `deep-translator`
- Input validation with friendly warning messages
- Clear success (`✓`) and error (`❌`) feedback in the output
- Trigger translation via button click **or** Enter key
- Shareable public link via Gradio's `share=True`
- Monochrome theme for a clean, minimal UI

---

## 🌐 Supported Languages

| Language | Code | Language | Code |
|----------|------|----------|------|
| English | `en` | Russian | `ru` |
| Spanish | `es` | Japanese | `ja` |
| French | `fr` | Korean | `ko` |
| German | `de` | Chinese (Simplified) | `zh-CN` |
| Italian | `it` | Arabic | `ar` |
| Portuguese | `pt` | Hindi | `hi` |
| Turkish | `tr` | Urdu | `ur` |

---

## 🛠️ Tech Stack

| Component | Technology |
|-----------|------------|
| Translation Engine | `deep-translator` (Google Translate API) |
| UI Framework | `gradio` |
| Language | Python 3 |
| Platform | Google Colab |

---

## 🚀 Getting Started

### 1. Open in Colab

Open the notebook directly in [Google Colab](https://colab.research.google.com/drive/1ePhCQor51b4H5ORzdJSP2rSLeExz488S).

### 2. Install dependencies

```bash
pip install deep-translator gradio
```

### 3. Run the notebook

Execute all cells. The Gradio interface will launch with a local and a public shareable link.

---

## 🧠 How It Works

1. User selects source and target languages from the dropdowns.
2. User enters text in the input box and clicks **Translate Now** (or presses Enter).
3. The app maps language names to their ISO codes using a built-in dictionary.
4. `GoogleTranslator` from `deep-translator` is called with the source/target codes.
5. The translated text is displayed with a `✓` prefix, or an error message if something goes wrong.

```
User Input + Language Selection → ISO Code Mapping → GoogleTranslator → Result
```

---

## 📁 Project Structure

```
task1_language_translation.ipynb   # Main notebook (Colab)
README.md                          # Project documentation
```

---

## ⚙️ Adding More Languages

To add a new language, extend the `language_map` dictionary and the `language_options` list:

```python
language_map = {
    ...
    'Dutch': 'nl',   # Add new language here
}

language_options = [
    ...
    'Dutch',          # Add to dropdown list here
]
```

Find the full list of supported language codes in the [Google Translate supported languages](https://cloud.google.com/translate/docs/languages) docs.

---

## 📄 License

This project was created for educational purposes as part of the **CodeAlpha Internship Program**.

---

## 🙌 Acknowledgements

- [CodeAlpha](https://www.codealpha.tech/) — Internship Task
- [deep-translator](https://github.com/nidhaloff/deep-translator) — Translation Library
- [Gradio](https://gradio.app/) — UI Framework
