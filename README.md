# strikesimple-images

The picture files StrikeSimple's content is shown with, hosted here so that anything can show one by its address. The repository is public: a picture's address is

```
https://raw.githubusercontent.com/ninidev030/strikesimple-images/main/images/<name>
```

and that address is what the content's library has as the picture's `url` (the `assets` table behind strikesimple-gateway, and `assets/assets.json` in strikesimple-events-db). The gateway answers every event and thesis with its picture's `url`, and the app shows the picture from here.

- **A file is named for its library record**: `images/steady-coyote.jpg` is the picture of the record `steady-coyote`. Lower-case letters, digits and dashes, then `.jpg` or `.gif`.
- **A file is never written over.** The picture at a name stays that picture: a crop saved for it is never drawn on another, and an address that is kept somewhere is not showing an old one. A new picture is a new file under a name of its own.
- **A file is not deleted while a record names it**, live or archived.
- **Three folders.** `images/` has the pictures of the content's library: what an event or a thesis is shown with. `avatar/` is for the pictures users are shown with, and `assets/` for any other picture the app shows; both are empty so far, and each holds a `.gitkeep` only because git keeps no empty folder.
- **Only pictures are here.** What to show of each (its crop), its credit and its licence are in its library record.

The first 79 files came from `assets/images/` in strikesimple-events-db (2026-12-13), each under the name it had there.
