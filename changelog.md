<!-- Raw Markdown twin of /changelog. Kept in sync manually. For full source history,
     see https://github.com/Tigrandza/markdown-web-clipper -->

# Changelog — Markdown Web Clipper

User-facing changes in each release. For full source history, see
https://github.com/Tigrandza/markdown-web-clipper

## 0.16.0 — December 1, 2026

- New: the extension is now available in 52 languages, up from 16. It now covers
  every language the Chrome Web Store supports, including Arabic, Hindi, Persian,
  Hebrew, Ukrainian, Greek, Thai, Swedish and Czech. It follows your browser's
  language. The 36 new translations were made with AI help and may have small
  mistakes; corrections are welcome at support@markdownwebclipper.com.

## 0.15.0 — November 30, 2026

- New: the popup now leads with one big "Copy as Markdown" button. Capture mode,
  template and frontmatter are under "More options", which is closed by default
  and remembers its state. No feature was removed.
- Fixed: clipping an open Gmail conversation now saves the messages (sender,
  recipients, date and text) instead of the whole Gmail page.
- Fixed: some page titles made Chrome refuse the download, so you got an error and
  no file. Invisible characters in titles are now removed, and if Chrome still
  refuses the name, the file is saved under a plain name.
- Fixed: when a clip fails, the error now says what to do (for example, reload the
  page, or allow access to local files), in your language.
- Fixed: long Gemini chats lost their beginning. All older messages are now loaded
  before the clip.
- Fixed: Claude chats could save messages in the wrong order; ChatGPT chats could be
  saved as complete while older messages were still loading.
- Changed: when you uninstall, the optional feedback form now gets a few rough
  values (browser, OS, days installed, number of clips as a range, last error
  type). It never gets a page address or error text. The privacy policy lists
  every value.

## 0.14.1 — November 14, 2026

- Fixed: ChatGPT clips lost their `## User` / `## ChatGPT` turn headings after
  ChatGPT redesigned its pages in early November. Shared links and your own
  logged-in conversations clip correctly again, including code blocks with their
  language, tables and math.
- Fixed: ChatGPT answers that used web search lost their source links, a bold date
  and parts of fact cards. The "Sources" links are kept now. The small source
  badges inside sentences are left out, because their links only appear when you
  click them.
- Fixed: clipping right after switching chats in the ChatGPT sidebar could mix in
  the chat you just left, and on a long chat it could skip the "scroll up" prompt
  and save only part of the conversation.
- Fixed: a short ChatGPT, Claude or Gemini conversation no longer switches the clip
  to Full Page. Before, a short chat saved the whole page, sidebar included, and
  later clips on that site stayed in Full Page mode.
- Fixed: on ChatGPT, a clip could press the hidden "Continue" button of the login
  dialog, which reloaded the page in the middle of the clip.

## 0.14.0 — November 10, 2026

- New: Settings → General → "Logseq-compatible frontmatter". When it is on,
  properties are written the way Logseq reads them: `tags: clippings, databases`
  instead of `tags: [clippings, databases]`, and no quotes around values. Leave it
  off if you use Obsidian, which needs real YAML lists.
- Changed: titles and other properties get quotes only when YAML needs them, so a
  clip now has `title: Markdown - Wikipedia` instead of
  `title: "Markdown - Wikipedia"`. Empty properties are written as `author:`
  instead of `author: ''`. Obsidian reads the old and new forms as the same value.
- Fixed: Settings → General → "Include frontmatter by default" was saved but did
  nothing. It now sets the frontmatter checkbox in the popup, and it controls
  right-click, keyboard-shortcut and batch saves, which have no checkbox.

## 0.13.1 — November 9, 2026

- Fixed: Wikipedia clips lost math, images and the infobox. Formulas such as
  a² + b² = c² now come through as LaTeX (`$$a^2 + b^2 = c^2$$`), including short
  inline ones; images link to the image file instead of the "File:" page; the
  infobox at the top of the article is kept as a table.
- Fixed: MDN pages lost every code example. They are back, in single clips and in
  batch clips.
- Fixed: on Python documentation pages, links to classes and functions written as
  code (for example `datetime`) disappeared from the text. They are kept now.
- Fixed: inside code blocks, a word like `author` or `share` could be deleted
  (`result.author` came out as `result.`). Code is no longer changed.

## 0.13.0 — November 7, 2026

- Clipper is now on Firefox Add-ons:
  https://addons.mozilla.org/firefox/addon/markdown-web-clipper-md/
- A Safari version for Mac, iPhone and iPad is built. It is not on the App Store yet;
  the link will appear here when Apple approves it.
- Fixed: your own site rules (Settings → Site Rules) were only used by the "Test on
  current tab" button and never changed a real clip. They now apply to every clip, in
  every browser. The built-in arXiv rule now applies to arxiv.org abstract pages too.

## 0.12.0 — November 1, 2026

- Clipper now runs on Firefox 140 and newer. It has been submitted to Firefox Add-ons;
  the install link will appear here once Mozilla approves it. On Firefox, clips go to
  your Downloads folder, the clipboard, Obsidian or a GitHub Gist. Firefox cannot save
  into a folder you pick, so "Save to folder" and the Pro "co-located images" option are
  not available there.
- On Firefox, the GitHub Gist destination and Pro ask for your permission before they
  send any data, using Firefox's built-in data-sharing prompt. You can change your
  answer later in Firefox under Add-ons → Clipper → Permissions and data.
- Chrome and Edge work as before. The popup and settings pages now load about 40 KB less
  styling code.

## 0.11.0 — October 30, 2026

- Clipper has been submitted to the Microsoft Edge Add-ons store. Until it is approved,
  Edge users can keep installing it from the Chrome Web Store. On the Edge store
  version, the "Rate" button opens the Edge Add-ons page instead of the Chrome Web Store.
- "Restore purchase" and the "Installed" button on this website now find Clipper whether
  you installed it from the Chrome Web Store or from Edge Add-ons.
- The download is about 1 MB smaller. Translator notes inside the language files are no
  longer shipped in the store package.

## 0.10.3 — October 30, 2026

- Images saved next to your notes now show up in any Markdown app, not only Obsidian.
  The image links now start from the note's own folder (for example
  `../attachments/My Page/photo.png`), which is how Typora, iA Writer, VS Code and most
  other editors read them. Obsidian's `![[...]]` links are unchanged.
- Saving the same page twice no longer shows the first clip's images in the second note,
  and a page saved from the popup no longer points at an image folder that doesn't exist.
- A clip with no saved images no longer leaves an empty folder in `attachments`.

## 0.10.2 — October 28, 2026

- When a clip fails, the error message has a new "Report this problem" button. It opens
  a short feedback form that already includes your Clipper version, the error, and the
  site's name (for example `example.com`), never the full page address. The message also
  stays on screen for 10 seconds instead of 4, so there is time to click it.
- The survey that opens if you uninstall Clipper now records which version you had, so
  a problem can be traced to the release that caused it.

## 0.10.1 — September 29, 2026

- Claude conversations save each answer once. After a claude.ai update in mid-September,
  every Claude reply was saved twice, and the first copy was stuck onto the end of your
  own message above it.

## 0.10.0 — September 28, 2026

- Clips made with a keyboard shortcut or the right-click menu now count toward the
  one-time review request. Before, only clips made from the popup counted.
- The review request now waits until your 10th clip, and "Not now" puts it off for
  another 20 clips. If you clip only by shortcut, it shows as a small card in the corner
  of the page, with the same buttons as the popup.
- "Never ask again" is phrased politely in every language. In Japanese, Russian and
  Chinese it read as a rebuke.

## 0.9.1 — September 16, 2026

- Alt+Shift+M copies on the first try. After about a minute of idle, or right after
  install, the copy shortcut used to do nothing at all, with no message.
- Code from GitHub keeps its language. READMEs used to arrive with bare code blocks, so
  nothing was highlighted in your notes.

## 0.9.0 — September 10, 2026

- AI chat conversations now save completely. ChatGPT, Claude and Gemini keep only a
  handful of turns in the page at a time and discard the rest as you scroll, so a long
  conversation used to arrive with just the last few turns and nothing before them.
  Clipper now collects turns as they appear, labels each one by speaker, and shows a
  banner on the page telling you what it still needs — usually a scroll to the top.
- You can clip the conversation you are reading, instead of making a share link first.
- New, optional: let Clipper start collecting the moment a conversation opens. Turn it
  on per site in Settings → Privacy; it is off until you do, and the extension asks for
  nothing extra beforehand. With it on, scrolling while you read is enough — there is no
  extra step when you clip.
- Maths and code survive the trip. ChatGPT draws formulas in a way that leaves nothing to
  copy, so they used to vanish; Gemini's code blocks arrived without their language, so
  nothing was highlighted in your notes.
- A clip is no longer lost when folder access expires. Chrome drops an extension's
  permission to write to your folder from time to time, and a long AI-chat clip used to
  die at the final step — after all the scrolling. It now saves to Downloads instead, and
  opening Clipper offers a single button to move it into your vault.
- Clipper no longer opens menus on the page while it works. On Gemini, clipping could
  leave a message's "…" menu sitting open afterwards.
- "Clip" no longer reads as "cut" in 15 languages. The translations described cutting
  something with scissors rather than saving a page.

## 0.8.0 — August 21, 2026

- Formulas on Wikipedia and other wikis now save as real formulas. Chemistry diagrams
  used to arrive as a block of raw LaTeX that your notes app showed as an error; they now
  render properly in Obsidian and anywhere else that draws maths.
- Fractions are no longer mangled. A page saying "4/3 π r³" used to be saved as "43 π r³"
  — a different number — because the fraction's divider was dropped during extraction.
- Chemical formulas keep their shape. "H₂O" and "(CH₃)₃CH" used to come out with spaces
  wedged in, as "H 2 O" and "(CH 3) 3 CH", and a formula that stacked a charge over a
  count could be split across two lines mid-sentence.
- Footnotes now work. References used to be saved as links pointing at a page you no
  longer have, so clicking one went nowhere; they are now real footnotes that your notes
  app can jump to, with the return arrows removed.
- The `created` date in a saved note now follows your own calendar. It was taken from UTC,
  so depending on your time zone an evening clip could be stamped with yesterday's or
  tomorrow's date.

## 0.7.0 — August 10, 2026

- The Settings sidebar's "Feedback" link and the popup's built-in template names (Article,
  AI chat, arXiv) are now translated into all 16 languages, instead of always showing in
  English.
- Fixed the Auto / Full Page / Selection toggle in the popup: in languages where a label
  was too long to fit, it used to get cut off unreadably. Labels now wrap onto multiple
  lines instead, so the full text is always visible.

## 0.6.1 — August 9, 2026

- Documentation-only release: published the 0.6.0 release notes below to this changelog.
  No extension changes.

## 0.6.0 — August 9, 2026

- After your fifth clip, Clipper may ask once for a Chrome Web Store review. There is no
  nag loop and no "are you enjoying it?" quiz — one honest ask, and "Never ask again"
  hides it forever. The request is translated into all 16 interface languages, and the
  popup grows to fit the banner instead of pushing your content off-screen.
- Fixed upgrade-dialog pricing text that displayed as "9 lifetime" instead of "$19
  lifetime" (and similar clipped prices) in every language with a $-formatted price.
- Website work on markdownwebclipper.com: structured-data and changelog fixes, a repaired
  demo poster with a reduced-motion play button, and the real 5.0 store rating replacing
  a placeholder.

## 0.5.0 — July 11, 2026

- The Chrome Web Store listing is now "Markdown Web Clipper — Save Webpage to Obsidian & Notes",
  with a rewritten description, updated across all 16 languages, so people searching the store for
  a Markdown clipper can find it. The extension itself is unchanged by this release.
- The rest of the release was website work on markdownwebclipper.com: a new "Life after Pocket"
  guide plus search and structured-data fixes.

## 0.4.0 — July 10, 2026

- The interface now ships in 16 languages. This release added Dutch, Indonesian, Italian, Korean,
  Polish, Turkish, Vietnamese, and Traditional Chinese; Chrome picks the closest match to your
  browser language automatically.

## 0.3.0 — June 21, 2026

- Open in Obsidian now works reliably for short clips. Previously, sending a small page (like a
  brief forum post) to Obsidian would bring the app to the front without creating a note, while
  longer pages worked fine. Every clip is now written into your vault and opened, no matter its
  length.

## 0.2.0 — June 11, 2026

- Full Page mode now captures the entire page as-is. Previously it still ran article
  extraction, so page chrome you may have wanted was stripped out.
- Selection mode now captures your selected text the instant you clip — fixing silent empty
  clips on dynamic pages that re-render when the popup opens.
- Clipping in Selection mode with nothing selected now shows a clear message instead of
  silently saving an empty file.
- New tooltips on the Auto / Full Page / Selection toggle explain what each mode captures.
- Smoother Pro checkout with proper loading feedback.
