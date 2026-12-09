# Christmas Party Invitation

An animated digital invitation: tap the gold wax seal, the envelope opens to a white draped room with carols playing. The scene is built in depth layers (room and garland, side table with the invitation card and a flower bowl, butterfly, front vases) that a slowly moving camera glides through. Guests can view the invitation, see party details, RSVP on WhatsApp and browse a photo gallery.

It's a plain static site (no build step), so it runs on Vercel, Netlify or GitHub Pages as is.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole page: layout, styles and script |
| `room-wide.jpg`, `room-tall.jpg` | The white draped room, for wide screens (computers) and tall screens (phones) |
| `lady.webp` | The lady in the wine gown at the centre of the room |
| `table.webp` | Side table the invitation card stands on |
| `garland.webp` | Pine and rose garland across the top of the drapes |
| `bowl.webp` | Flower bowl on the floor beside the table |
| `vase-left.webp`, `vase-right.webp` | Tall front vases that frame the scene |
| `butterfly.webp` | The gold butterfly that flutters around the room |
| `seal.png` | The gold laurel wax seal |
| `velvet.jpg` | Wine velvet texture on the envelope doors |
| `og.jpg` | Link-preview image shown when the link is shared (WhatsApp, etc.) |
| `carols.mp3` | Music that starts when the seal is tapped |
| `gallery/` | Gallery photos (`g1.jpg`) and their small previews (`g1-t.jpg`) |

## Changing the party details

Open `index.html` and find the block that starts with `/* ===== Edit everything about the party here ===== */`. Everything guests read is set there: title, host, date, time, venue, dress code, schedule, RSVP WhatsApp number, contacts and gallery photos.

To add gallery photos, put the files in `gallery/` and add a line to `gallery: [...]` in that block:

```js
["gallery/g3.jpg", "gallery/g3-t.jpg", "Your caption here"]
```

## Personal links for each guest

Add a guest's name to the end of the link after `#`, using hyphens between words:

```
https://your-site.vercel.app/#ada-obi
```

The page then greets them as "Dear Ada Obi" and fills their name into the RSVP form.

## Music

`carols.mp3` loops while the invitation is open. To change it, replace the file with another MP3 of the same name, using music you have the right to play on a website.

## Deploying on Vercel

1. In Vercel, choose **Add New → Project** and import this GitHub repository.
2. Leave the framework preset as **Other** and the build settings empty.
3. Deploy. Every push to `main` then redeploys automatically.

## Link preview on WhatsApp

The `<head>` of `index.html` has Open Graph tags so a preview card with `og.jpg` shows when the link is shared. For it to work, the image URL must be absolute, so the tags point at https://christmas-invite-livid.vercel.app — update them if the address changes. WhatsApp caches previews, so if an old one shows, share the link in a fresh chat or re-scrape it with Facebook's Sharing Debugger.
