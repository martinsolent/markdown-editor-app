<h1>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.png">
    <img src="assets/logo-light.png" alt="Markdown Editor" width="440">
  </picture>
</h1>

A Markdown editor in a single web page. You write in a visual view with a toolbar, or switch to the Markdown source, then save your work as a Markdown file, a web page or a backup. There's a built-in Markdown guide and a 25-step tutorial for people who have never used Markdown.

**[Open the app](https://martinsolent.github.io/markdown-editor-app/)** · **[Download index.html](#downloaded-on-your-own-computer-recommended)** · **[About page and video](https://martinsolent.github.io/markdown-editor-app/about.html)**

![The editor in the visual view, showing a heading, a list, a quote and a table](screenshots/visual-view.png)

## Contents

- [Features](#features)
- [Two ways to use it](#two-ways-to-use-it)
- [How to use it](#how-to-use-it)
- [Browser support](#browser-support)
- [Turning on GitHub Pages](#turning-on-github-pages)
- [How it's built](#how-its-built)

## Features

- Visual and Markdown views. Edit in either and switch whenever you like; the Markdown text is what gets saved.
- A toolbar for headings, bold, italic, strikethrough, inline code, bulleted and numbered lists, and a Clear button to go back to a plain paragraph.
- An Insert menu for links, images, videos, quotes, code blocks and horizontal lines.
- Image help: buttons that search Openverse, Wikimedia Commons and Unsplash for pictures you're allowed to use, plus an optional credit line under the image.
- Videos from YouTube, Vimeo or your own .mp4 files. They stay as plain links in the Markdown and become players in the web page export.
- Save as Markdown (.md), as a standalone web page (.html), or as a backup (.json). Open reads all three back in.
- A folder workflow in Chrome and Edge: choose a folder, pick images from it and save straight into it.
- A Markdown guide with examples you can insert or copy, and a step-by-step tutorial that remembers your ticks.
- Light and dark themes.
- Works on phones and tablets as well as computers.

| Markdown view | Markdown guide |
| --- | --- |
| ![The same document shown as Markdown source text](screenshots/markdown-view.png) | ![The Markdown guide panel open beside the editor, with examples and Insert buttons](screenshots/markdown-guide.png) |
| **Light theme** | **On a phone** |
| ![The editor in the light theme](screenshots/light-theme.png) | <img src="screenshots/mobile.png" alt="The editor on a 375 pixel wide phone screen" width="260"> |

## Two ways to use it

### Online, through GitHub Pages

Go to **<https://martinsolent.github.io/markdown-editor-app/>** and start writing. This is the quickest way in and it's fine for text, links and images that are already online (you paste in their web address).

YouTube and Vimeo videos play in a web page you export, once that page is online too.

### Downloaded, on your own computer (recommended)

If you want to use pictures and videos from your own computer, download the app and run it from a folder.

1. Download just the app file: right-click **[index.html](https://raw.githubusercontent.com/martinsolent/markdown-editor-app/main/index.html)**, choose **Save link as…** (or **Download linked file** in Safari) and keep the name `index.html`. You can also open [index.html on GitHub](https://github.com/martinsolent/markdown-editor-app/blob/main/index.html) and click the **Download raw file** button (the downward arrow above the code). You don't need anything else from this repository.
2. Make a folder for your work, for example `my-notes`, and put `index.html` in it.
3. Inside that folder, make a folder called `images` (and `videos` if you need one) and put your pictures in it.
4. Double-click `index.html` to open it in Chrome or Edge.
5. Click **Choose folder…** and pick your `my-notes` folder. Allow the browser to edit files when it asks.

Why this works better:

- **Insert > Image** lists the pictures in your folder, so you pick one instead of typing a path.
- The image is written into the Markdown as a relative path such as `images/harbour.jpg`. Keep the .md or .html file in the same folder and the pictures still show up when you move or share the whole folder.
- **Save** writes your file straight into the folder instead of sending it to Downloads.
- Local .mp4 videos play in the exported web page, whether it's opened from your computer or put online.

One thing to know about YouTube: an exported .html page opened from your own computer can't play YouTube videos (YouTube shows "Error 153"). The page shows a thumbnail that links to the video on YouTube instead. Once you put the page online, for example on GitHub Pages, the video plays in the page.

The app still loads its helper libraries and fonts from the internet, so you need a connection the first time you open it.

## How to use it

### Write

Type in the visual view as you would in a word processor. Use the **Paragraph** menu for headings and the buttons for bold, italic, lists and so on. Click **Markdown** at the top right to see and edit the source text, and **Visual** to go back.

Click **New** to clear the example text and start your own document. **Show the example document**, at the bottom of the page, brings the example back.

### Insert links, images and videos

Open the **Insert** menu.

![The Insert menu open, listing Link, Image, Video, Quote, Code block and Horizontal line](screenshots/insert-menu.png)

For an image, fill in a short description for screen readers, then either paste a web address or click **Browse for image…** to pick one from your folder.

![The Insert image box, with fields for the description, image address and an optional credit](screenshots/insert-image.png)

Open **Need an image? Find one you're allowed to use** to search Openverse, Wikimedia Commons or Unsplash. Each button is set to show images you can reuse. On the image's page, right-click the picture, choose **Copy image address** and paste it into the box. If the licence asks for credit (CC BY, for example), type it into **Credit**.

For a video, paste a YouTube or Vimeo link, or browse for an .mp4 file in your folder.

### Save and open

Type a file name, pick a format from the menu beside it, and click **Save**.

- **Markdown (.md)** is the plain text file. Use it for GitHub, notes apps and anything else that reads Markdown.
- **Web page (.html)** is a finished page with its own styling. Save it in the same folder as your images.
- **Backup (.json)** keeps your text, file name, chosen format and theme. Images and videos are saved as paths, so keep them in the folder.

With a folder chosen, Save writes into it. Without one (or in Safari and Firefox), the file goes to your Downloads folder. **Open** reads .md, .html and .json files back in.

The app doesn't keep your text between visits, so save before you close the page.

### Learn Markdown as you go

Click **Markdown guide** for examples of every common element, each with Insert and Copy buttons. Click **Tutorial** for 25 short steps that take you from an empty folder to a saved Markdown file and web page. Your ticks are remembered.

![The Tutorial panel showing Part 1, Get set up, with tick boxes for each step](screenshots/tutorial.png)

## Browser support

Everything works in current versions of Chrome, Edge, Firefox and Safari. **Choose folder** and saving straight into a folder only work in Chrome and Edge, because they're the only browsers with the File System Access API. In Safari and Firefox, Save downloads the file and you move it into your folder yourself.

## Turning on GitHub Pages

The online link above works once GitHub Pages is switched on for this repository. To turn it on (or to host your own copy after forking):

1. On GitHub, open the repository and go to **Settings > Pages**.
2. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
3. Choose the **main** branch and the **/ (root)** folder, then click **Save**.
4. Wait a minute or two. The site appears at `https://<your-username>.github.io/markdown-editor-app/`.

GitHub Pages needs a public repository on a free GitHub account.

## How it's built

The whole app is one file, [index.html](index.html), with no build step. It uses:

- [marked](https://marked.js.org/) to turn Markdown into HTML
- [Turndown](https://github.com/mixmark-io/turndown) and its GFM plugin to turn the visual view back into Markdown
- [DOMPurify](https://github.com/cure53/DOMPurify) to clean the HTML before it's shown
- [DM Sans](https://fonts.google.com/specimen/DM+Sans) and [JetBrains Mono](https://fonts.google.com/specimen/JetBrains+Mono) from Google Fonts

The libraries load from jsDelivr. Colours follow GitHub's Primer theme.

Your writing stays on your computer. Nothing is sent to a server. The browser only remembers your settings (theme, panel and tutorial ticks).
