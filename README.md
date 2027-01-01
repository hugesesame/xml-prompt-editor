# XML Prompt Editor

English | [日本語](README.ja.md)

**Open the App: <https://hugesesame.github.io/xml-prompt-editor/>**

Answer a few plain questions and get a clearly structured XML prompt for any AI chat. You never type a tag.

![The editor in Day Mode: templates on the left, questions in the middle, the finished XML prompt on the right](images/en-day.png)

## Open the App

Go to **<https://hugesesame.github.io/xml-prompt-editor/>** on a computer, tablet or phone. It is free, and there is no account to create and nothing to install.

To come back easily, bookmark the page. On a phone, choose **Add to Home Screen** from the browser menu.

## How to Use

1. **Pick a template** close to what you need, such as Email Reply. To start from nothing, press **Clear All**.
2. **Replace the parts in square brackets** with your own details. Press **Blanks Left to Fill** to jump to the next one.
3. **Press Copy XML.**
4. **Paste it into your AI chat** (ChatGPT, Claude, Gemini or any other) and send it.

To keep the prompt as a file, press **Export** instead. Chrome and Edge on a computer ask where to save it and what to call it. Other browsers use their own download setting, usually the Downloads folder.

Only the first question is required. Questions you leave empty are left out of the prompt.

If you use the same prompt often, press **Save as Template** to keep it under My Templates. Press the pencil next to a saved template to rename it, or the × to delete it.

## Why XML

When instructions, background and pasted text run together, an AI can mistake one for another. XML tags mark where each part starts and ends:

```xml
<task>
Write a reply to the email below. I want to move the meeting to next week.
</task>

<material>
Hi, are we still on for Thursday at 3?
</material>

<constraints>
Keep it under 150 words.
</constraints>
```

## Features

- Six templates: Email Reply, Document Summary, Proofreading, Idea Brainstorm, Topic Explainer and App Development
- Your own templates, saved in the browser, with names you can change later
- Export to an `.xml` file, in a place you choose (Chrome and Edge on a computer)
- Live preview that highlights the part you are writing
- English and Japanese
- Day Mode and Night Mode
- Full Screen (hidden where the browser does not support it, such as iPhone)
- Works on phones, tablets and computers

![The same screen in Night Mode](images/en-night.png)

## Privacy

What you write is stored only in your browser and is never sent anywhere. The page loads one font from Google Fonts; without a connection it uses a font already on your device.

Clearing your browser data also deletes your draft and saved templates.

## Use It on Your Own Computer

You can keep a copy on your computer and use it without an internet connection.

1. [Download the ZIP file](https://github.com/hugesesame/xml-prompt-editor/archive/refs/heads/main.zip).
2. Open the ZIP file to unpack it. On Windows, right-click it and choose **Extract All**. On a Mac, double-click it.
3. In the unpacked folder, double-click **index.html**. The app opens in your browser.

Keep `index.html` somewhere easy to find. It is the only file the app needs, so you can delete the rest.

Your copy does not update itself. To get the latest version, download it again.

## Common Questions

**My saved templates are missing.**

They are stored in the browser where you saved them. They do not appear in another browser, on another device, or in a private window. The website and a downloaded copy also keep separate templates.

**There is no Full Screen button.**

Some browsers, including those on iPhone, do not support it. Everything else works the same.

**The copy button does not work.**

Select the text under Your Prompt and copy it by hand.

**The exported file looks slightly different from the copied text.**

The file has an extra `<prompt>` tag around everything, and signs such as `&` are written as `&amp;`. This lets other apps open it as a correct XML file. The meaning is the same.

## Publish Your Own Copy

For people who use GitHub: fork this repository, open **Settings → Pages**, and deploy from the root of the `main` branch. There is no build step.

## License

[MIT](LICENSE)
