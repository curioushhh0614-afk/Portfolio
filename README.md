# Maggi After Segs

## 1. Set up orders (Firebase, once)
1. At console.firebase.google.com, create a project.
2. Authentication > Sign-in method: enable **Anonymous** and **Email/Password**.
3. Authentication > Users > Add user: email `kitchen@example.com` and your kitchen password. Copy the **User UID**.
4. Firestore Database > Create database (production mode). In **Rules**, paste `firestore.rules`, replace `PASTE_KITCHEN_USER_UID` with that UID, and Publish.
5. Project settings > Your apps > Web. Copy `apiKey`, `authDomain`, `projectId` and `appId` into `config.js`.

These four values are meant to be public; the rules protect the orders. Never put the password in any file.

## 2. Host on GitHub Pages
1. Create a repository (public on a free account).
2. Add file > Upload files: drag in every file, with no folders.
3. Settings > Pages > Deploy from a branch > `main`, `/ (root)` > Save.

Your site appears at `https://USERNAME.github.io/REPOSITORY/`. The kitchen page is that address plus `#kitchen`.

## Changing images
Upload a file with the same name to the root (names are case-sensitive):
`cover.jpg`, `masala-maggi.jpg`, `cheese-maggi.jpg`, `egg-maggi.jpg`, `masala-oats.jpg`, `nachos.jpg`, `boiled-egg.jpg`.
Dish photos are optional and appear automatically. Updates can take a few minutes.
