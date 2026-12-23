# Attach screenshots and videos on GitHub

Stop if the page won't open, you lack access, an upload fails or you cannot confirm an attachment. Give the user the page URL, what you observed and what remains pending. They may need to sign in or grant access, but do not assume the cause. Once the problem is resolved, resume in the browser at the unfinished step.

1. For a new PR, keep the files local until you create a draft with the verified text. Open the PR page in the browser. For an issue, use its own page.
2. Drop or paste each file into the comment box. If the browser tool lacks a file picker, use its upload action on an `<input type="file">` you add to the page and dispatch a `paste` event with the file on the comment box.
3. Wait for GitHub to insert each attachment link (`https://github.com/user-attachments/assets/…`). Copy the links and remove only what you added, without posting the comment.
4. Verify the description or comment with the links before publishing it. You can use the CLI or API for the text alone. Confirm on the page that each image loads and each video plays.
