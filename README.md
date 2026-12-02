# Ready for AI: Learning Platform

The YAAACE Ready for AI learning platform: courses for Ontario secondary students (Grades 9 to 12), educators and administrators. It is a static site with no build step and no dependencies.

## Files

| File | Contents |
|---|---|
| `index.html` | Page shell: header, navigation, footer and assistant panel |
| `styles.css` | All styles, including light and dark themes |
| `app.js` | Course content, routing, lessons, quizzes, placement diagnostic, guided tour |
| `yaaace-logo.png`, `yaaace-seal.png` | YAAACE logo and seal |

## Viewing it

Open `index.html` in a browser. Fonts load from Google Fonts; offline, the site uses a system font.

## Publishing with GitHub Pages

1. Create a repository on GitHub and upload these files to its root.
2. In the repository, open Settings, then Pages.
3. Under "Build and deployment", choose "Deploy from a branch", select the `main` branch and the `/ (root)` folder, and save.
4. The site is published at `https://<username>.github.io/<repository>/` after a minute or two.

A site published from a public repository is visible to anyone with the link.

## Status of the content

- Grade 9 Unit 1 is written in full. Other units have headings, key points and figures, with full lesson text to come.
- Videos are sample placeholders that stand in for recordings.
- Placement diagnostic questions are samples.
- The Assistant answers only when the site runs as a hosted Claude page. In this copy it is not available; search and help still work.

## Data

Nothing is sent to a server. Progress, quiz scores, highlights, notes and the placement result are stored in the visitor's browser on that device. Uploaded worksheets are not stored.

## Editing content

Course content is in `app.js`. The student courses are defined in `STUDENT`, the educator sessions in `EDU`, the administrator topics in `ADMIN`, and the placement questions in `PLACE`.
