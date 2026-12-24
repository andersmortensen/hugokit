<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/mark-dark.png">
    <img src="docs/mark-light.png" width="96" alt="HugoKit">
  </picture>
</p>

# HugoKit

A Mac app for [Hugo](https://gohugo.io). Write your pages, run the server and publish your site from one window.

[Download](https://github.com/andersmortensen/hugokit/releases/latest) · [hugokit.com](https://hugokit.com) · [Docs](https://hugokit.com/docs/) · [Report a bug](https://github.com/andersmortensen/hugokit/issues)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/screenshot-content-dark.webp">
  <img src="docs/screenshot-content-light.webp" alt="HugoKit on a site's pages: the list on the left, an open page in the middle and the inspector with its front matter on the right.">
</picture>

HugoKit finds Hugo on your Mac, or installs it, and does with buttons what you would otherwise do in a terminal. Your site stays an ordinary Hugo project, so you can go on using the terminal and other editors beside it.

## Where things are

| Place | What is there |
|---|---|
| **Sidebar** | Your sites, in groups if you like. A dot shows whether a site's server is running. |
| **Pages** `⌘1` | The site's pages, the editor and an inspector |
| **Media** `⌘2` | Its images, audio, video and PDFs, album by album |
| **Site** `⌘3` | General, Server, Publishing, Theme, Config, Check and History |
| **Toolbar** | Start and Stop, the server's address, the log and **Publish** |
| **All Sites** `⌘0` | Every site in one table, with drafts and when it was last published |

## Features

### Write

- Edit Markdown beside the list of pages. Split shows the page the way Hugo renders it, next to the text.
- Front matter, the page's own files, the pages that link to it and its earlier versions are in the inspector.
- Search titles, paths and text in the whole site, and find and replace in a page. Filter by drafts, or by what has changed since the last commit.
- Start from an archetype, duplicate a page or make a draft of a translation. Change tags and draft status on many pages at once, after seeing every line that will change.
- Rename or move a page, and HugoKit can keep its old address working.
- Drop photos in the text or in Media, also straight from Photos. HEIC becomes JPEG, which Hugo can resize.

### Run

- Start and stop a server for each site. Those that were running when you quit start again when HugoKit opens.
- When a build fails, the log opens with the file, the line and the reason. A click goes there.
- Open the site on a phone on the same network with a QR code.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/screenshot-dashboard-dark.webp">
  <img src="docs/screenshot-dashboard-light.webp" alt="The overview of one site in HugoKit: the pages to go on with, the drafts, and what has changed since the last commit.">
</picture>

### Check

- One list of what is worth fixing: what would stop a publish, broken links, missing alt text, large images, old config keys and tags spelled in two ways.
- Where HugoKit can fix something, it shows the lines it will change first.
- Before HugoKit changes a file, it keeps a copy you can put back.

### Publish

- To GitHub Pages, built by GitHub Actions or on your Mac, and to any web host over SFTP or FTP.
- See what is new since the last publish, with pages by title and removed files first, before anything is sent. Over SFTP and FTP, only what has changed is uploaded.
- Publish to several places from one site, such as production and staging. If one fails, the others go on.

### Set up

- Create a site from the HugoKit Starter or from scratch, clone one from a Git URL, or let HugoKit find the sites in a folder.
- Edit the config as fields or as text, and see the changed lines before you save.
- Start a blank theme, and preview a template with a page that uses it.
- Look things up in Hugo Reference, in a window of its own.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/screenshot-sites-dark.webp">
  <img src="docs/screenshot-sites-light.webp" alt="All Sites in HugoKit: a table of every site with its server, pages, drafts and when it was last published.">
</picture>

## Shortcuts

| | |
|---|---|
| `⌘N` | New page |
| `⌘S` | Save the page or the config |
| `⌘F` · `⌥⌘F` | Search or find · replace |
| `⌥⌘I` | Show or hide the inspector |
| `⌘R` · `⌘.` | Start · stop the server |
| `⌥⌘R` | Open the site in the browser |
| `⇧⌘Y` | Show or hide the log |
| `⌥⌘P` | Check the site |
| `⌘P` | Publish |
| `⇧⌘T` | Template Preview |
| `⌥⌘0` | Hugo Reference |

## Install

1. Download the latest DMG from [Releases](https://github.com/andersmortensen/hugokit/releases/latest).
2. Open it and drag HugoKit to Applications.
3. Open HugoKit. It finds Hugo, or offers to install it, and helps you add your first site.

The app is signed with a Developer ID and notarized by Apple. It updates itself with Sparkle (**HugoKit → Check for Updates…**).

### Requirements

- macOS 26 (Tahoe) or later, on Apple silicon or Intel
- Hugo – HugoKit installs it for you if you don't have it
- `sshpass`, only for SFTP with a password (`brew install sshpass`). An SSH key from `~/.ssh` needs nothing extra.

## Good to know

- **No account.** There is no HugoKit server either. The app talks to Hugo, Git and your host, and [the privacy page](https://hugokit.com/privacy/) lists what it sends over the network. Passwords and the GitHub token are kept in the macOS Keychain.
- **What it adds to your site.** `.hugokit/` holds what was last sent to each target, and HugoKit adds it to your `.gitignore`. If GitHub builds the site, HugoKit also writes `.github/workflows/hugo-deploy.yml`.
- **Where it can publish.** GitHub Pages, SFTP and FTP. Netlify, Vercel and Cloudflare Pages are not supported.

## This repository

HugoKit is closed source. This repo has the releases, the issue tracker and this README. Bug reports and feature requests are welcome – [open an issue](https://github.com/andersmortensen/hugokit/issues).

For anything else: [hello@hugokit.com](mailto:hello@hugokit.com)

## License

Proprietary. © 2026 Anders Mortensen. All rights reserved. The end user license agreement is [LICENSE.txt](LICENSE.txt) – read it here before you download; the DMG carries the app alone.
