# Posterphobia

A single-page poster shop. Visitors browse posters, add one or more copies of each to a cart, then send you a pre-written email with their name, phone number and cart.

## Folder structure

```
posterphobia/
  index.html   the whole website (HTML, CSS and JavaScript)
  README.md    this file
  assets/      logo.png and the poster images (p01.jpg to p16.jpg)
```

## Put it online with GitHub Pages

1. Create a new repository on GitHub.
2. Upload `index.html`, `README.md` and the `assets` folder to the top level of the repository.
3. Open Settings, then Pages. Under Source choose "Deploy from a branch", pick `main` and `/ (root)`, then Save.
4. After a minute your site is live at `https://YOUR-USERNAME.github.io/YOUR-REPOSITORY/`.

## Change your details

Open `index.html` and look for `EDIT HERE` near the bottom.

- `CONFIG.brand`: the shop name
- `CONFIG.email`: where orders are sent
- `CONFIG.imageFolder`: the folder with your images, `"assets/"` by default. If it is wrong, the site also tries `images/`, `img/` and the top level on its own.
- `CONFIG.bulkAt`: total posters (copies count) needed for the bulk discount, currently 5

## Add or change a poster

1. Put the image in your image folder, for example `assets/p17.jpg`.
2. Add one line to the `P` list in `index.html`:
   `{f:"p17.jpg",n:"Poster title",c:"Category",r:0.667,t:"keywords for the helper bot"}`
   `r` is the image width divided by its height.
3. Keep file names simple: no spaces or special characters.

## Notes

- There are no prices on the site. Orders are confirmed by email.
- Orders open the visitor's email app. A "Copy text" button is there as a backup.
- Several posters carry other companies' logos and fan-made artwork. Check you have the right to sell them.
