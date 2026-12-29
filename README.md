# XML Prompt Editor

English | [日本語](README.ja.md)

Answer a few plain questions and get a clearly structured XML prompt for any AI chat. You never type a tag.

![The editor in Day Mode: templates on the left, questions in the middle, the finished XML prompt on the right](images/en-day.png)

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

## How to Use

1. Pick a template, or press **Clear All** to start from nothing.
2. Fill in the parts in square brackets. The **Blanks Left to Fill** link takes you to the next one.
3. Press **Copy XML** and paste the result into your AI chat.

Only the first question is required. Questions you leave empty are left out of the prompt.

## Features

- Five templates: Email Reply, Document Summary, Proofreading, Idea Brainstorm and Topic Explainer
- Your own templates, saved in the browser
- Live preview that highlights the part you are writing
- English and Japanese
- Day Mode and Night Mode
- Full Screen (hidden where the browser does not support it, such as iPhone)
- Works on phones, tablets and computers

![The same screen in Night Mode](images/en-night.png)

## Privacy

What you write is stored only in your browser and is never sent anywhere. The page loads one font from Google Fonts; without a connection it uses a font already on your device.

Clearing your browser data also deletes your draft and saved templates.

## Run It Yourself

Download `index.html` and open it in a browser. There is nothing to install or build.

To publish your own copy, push the repository to GitHub, open **Settings → Pages**, and deploy from the root of the `main` branch.

## License

[MIT](LICENSE)
