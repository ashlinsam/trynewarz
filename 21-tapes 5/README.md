# 21 Tapes

A 21st-birthday keepsake: 21 cassette tapes, each holding a voice recording from a friend. Tapping a physical NFC card unlocks that friend's tape. She picks it from the stack, puts it in a Walkman to listen, and prints Polaroids of their memories together.

This is a single static page with no build step and no dependencies.

## Run it locally

Open `index.html` through a local web server rather than by double-clicking it, so the sound files can load:

```
python3 -m http.server 8000
```

Then visit http://localhost:8000.

## Where things go

- `tapes/`: each friend's recording, named `tape-01.mp3` to `tape-21.mp3`. They're picked up automatically.
- `music/background.mp3`: the background soundtrack. It starts on her first tap.
- `assets/`: the photographs the page uses.

## Publish on Render

1. In Render, choose **New → Static Site** and connect this GitHub repository.
2. Leave **Build Command** empty, and set **Publish Directory** to `.` (a single full stop).
3. Click **Create Static Site**. Every time you push to GitHub, Render redeploys automatically.

## Publish with GitHub Pages

1. Push this folder to a repository.
2. Go to **Settings → Pages**, set **Source** to "Deploy from a branch", and choose `main` / `(root)`.
3. The site appears at `https://<your-username>.github.io/<repo-name>/`.

The empty `.nojekyll` file tells GitHub Pages to serve the files exactly as they are.

## Adding the personal content

All personal content lives in one place: the `TAPES` list near the top of the script in `index.html`. Each tape has:

| Field | What it is |
|---|---|
| `id` | Tape number, `"01"` to `"21"` |
| `token` | The unguessable code on that friend's NFC card |
| `name` | The friend's name, handwritten on the labels |
| `audio` | Leave as `null`: the recording is read from `tapes/tape-07.mp3` automatically (you can point it at a different file instead) |
| `photos` | List of `{ id, src, caption, date, location }` (`[]` hides the camera for that friend) |
| `spine`, `front`, `label`, `cassetteColor` | Which cassette photos and ink style that tape uses |

Other optional slots, set near the `TAPES` list:

- `LAMP.src`: a cut-out photo of a brass desk lamp for the opening scene.
- `MUSIC.src`: the background soundtrack (currently `music/background.mp3`).
- Sound effects: add MP3s to `assets/audio/sfx/` (see the README in that folder).

## NFC cards

Each card should open the site with that tape's token:

```
https://<your-site>/#u-<token>
```

For example, `#u-Tc8vP5gJyA` unlocks tape 07. The tokens are in the `TAPES` list. Before writing the cards, replace them with your own random codes (letters and numbers, 10 or more characters).

## Privacy: please read before adding real recordings

GitHub Pages sites are **public**. Anyone with the link, or anyone browsing the repository, can download every file in it, including recordings and photos. The NFC tokens only hide tapes inside the page; they are not real protection.

For real recordings and photos, either:

- keep the repository **private** and host the site somewhere with access control (for example Netlify or Vercel with password protection, or Cloudflare Access), or
- serve the media from private storage through short-lived links, with the token checked on a server.

## Assets

`assets/` contains the photographs used by the page as lossless or high-quality WebP: the Walkman, the camera, the three cassette fronts, three cassette spines (with the original album text removed), the walnut desk and the magnetic tape pieces. Before making the site public, confirm you have permission to use any photographs you didn't take yourself.

## Browser support

Built for iPhone Safari in portrait first, and also works on desktop browsers. The moving magnetic tape uses WebGL. When WebGL isn't available, or the visitor's "Reduce Motion" setting is on, a static photograph of the tape is shown instead.
