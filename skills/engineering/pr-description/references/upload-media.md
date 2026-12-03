# Uploading media through the browser

Use this when the CLI or API cannot attach an image or video to a pull request, issue, or comment. The platform's web page can, in a browser tab signed in as the human.

1. Open the pull request or issue in the browser your harness offers, such as T3 Code's.
2. Drop or paste the file into its comment box. When clicking the box's add-files control opens no file picker your tools can answer, add an `<input type="file">` to the page with a script, set the file on it with the browser tool's upload action, then dispatch a `paste` event carrying that file on the comment box.
3. Wait for the platform to insert the media's link into the box, such as an `<img … src="https://github.com/user-attachments/assets/…">` tag on GitHub. Copy it, then empty the box without posting.
4. Put the link in the description or comment through the CLI or API, such as `gh pr edit --body-file`, and check that the media shows on the page.
