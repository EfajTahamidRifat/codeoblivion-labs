# CodeOblivion quests with automatic tests

Solve quests in your own repository and let GitHub test them for you. The CodeOblivion app can then mark them as **Tests passed**.

## Set up once

1. Press **Use this template**, then **Create a new repository**. Keep the name `codeoblivion-labs` and make it **public**.
2. In the CodeOblivion app, open one of the quests below and copy your player code.
3. Replace the text in `player.txt` with your code and commit it.
4. Open the **Actions** tab of your new repository. If GitHub asks, press the button that turns workflows on. If you see no button, Actions is already on. You can also check **Settings → Actions → General**.

The tests run in **your own** GitHub account. GitHub Actions is free for public repositories. If Actions is off, no tests run and the app can't check your work.

## Solve a quest

1. Open the quest's folder in `quests/` and read its `README.md`.
2. In the starter file, delete the line that says `DELETE THIS LINE TO START`, then write your solution.
3. Run `bash test.sh` in that folder to test on your own computer.
4. Commit and push. The **Actions** tab runs the tests.
5. When the tick is green, press **Check my work** in the app.

## Safety

- Your repository is public. Never add passwords, API keys, tokens, or private details about yourself or other people.
- The tests only need to read your code. Do not add secrets, and do not change the workflow file.
- CodeOblivion never asks for your GitHub password or a token.
- Read code from the internet or from AI before you run it.

## Using AI

We do not recommend letting AI do your quests unless you are already an expert. If AI generates the full code:

1. Read it until you understand every line.
2. Write it again yourself, by hand. Do not copy and paste.
3. Run it and fix your mistakes.
4. Then push it and complete the quest.

## Rules

Change only the starter files and `player.txt`. Do not add files to a quest's folder. The app checks that the tests are unchanged.

| Quest | Language | Level |
|---|---|---|
| GR-0017 Build a file organizer | Python | Easy |
| GR-0018 Catch the mutable default bug | Python | Easy |
| GR-0023 Build a debounced search box | JavaScript | Easy |
| GR-0025 Write a small HTTP server | JavaScript | Medium |
| GR-0032 Validate data at the border | TypeScript | Medium |
| GR-0035 Build a command-line bank | Java | Easy |
| GR-0047 Build a CLI argument parser | Rust | Easy |
| GR-0057 Build a rate limiter | Go | Hard |
| GR-0059 Build a dynamic array | C | Easy |
| GR-0074 Write a mini router | PHP | Medium |
