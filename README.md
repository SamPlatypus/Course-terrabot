# TerraBot

TerraBot is an offline permaculture Q&A. It answers from the notes of the Understory course: the ethics, Holmgren's twelve principles, and the 72-hour PDC topics. It's a standalone copy of the Ask screen from the Understory app.

Everything is in one file, `index.html`: the interface, the search, and all the notes. It needs no server and no build step, and nothing you type leaves the browser.

## Use it

- **On your computer:** open `index.html` in any browser.
- **On the web:** in this repository's Settings → Pages, set the source to "Deploy from a branch", pick `main` and `/ (root)`, and save. The page then appears at `https://<your-user>.github.io/<this-repo>/`.

`index.html?topic=m01` through `?topic=m12` opens the chat on that module's principle.

## Update the notes

The notes are copied from `src/lib/terrabot.ts` in the Understory app. After the notes change there, refresh the copy here:

```sh
node --experimental-strip-types scripts/sync-notes.mjs ../understory-permaculture
```

The argument is the path to an Understory checkout. This needs Node 22.6 or later.
