# Using a GitHub testing branch with this project

This is all done in Lovable's settings and on GitHub. No code changes are needed.

## 1. Connect GitHub (one time)
- Desktop: open **More** (the tab above the preview). In its left sidebar, under the **Settings** group, choose **Git**. Another way: in the chat box, click **+** -> **Project** -> **GitHub**.
- Mobile: Chat mode -> **+** -> **Project** -> **GitHub**.
- Click **Connect GitHub** and approve access on GitHub. Lovable creates a new private repository synced to `main`.
- If there's no Connect button, ask a workspace owner or admin to add the GitHub connection first.

## 2. Create the testing branch
- In GitHub, open the repo -> branch dropdown -> type `testing` -> "Create branch: testing from main".
- You can also create a branch from the branch picker in Lovable's Git settings.

## 3. Switch Lovable to the testing branch
- More -> Git -> branch picker -> choose `testing`.
- From then on, Lovable's edits go to `testing`, and pushes to `testing` from GitHub show up in Lovable.

## 4. Switch back
- Same branch picker -> choose `main`. Lovable loads `main` again.
- Lovable syncs one branch at a time. Changes on the other branch don't show up until you switch to it.

## 5. Move testing work into main
- In GitHub, open a Pull Request from `testing` into `main` and merge it.
- Then switch Lovable back to `main` to see the merged result.

## Things to know
- Only one branch syncs at a time.
- The database and live data are shared by both branches. Testing changes to tables or data affect the real app.
- Publishing puts whatever branch is synced right now on your live site. Switch back to `main` before you publish.
- Lovable Drafts are another option: you can try changes in a draft without using GitHub branches.
