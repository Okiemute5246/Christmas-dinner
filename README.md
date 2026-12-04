# Christmas Party Invitation

An animated digital invitation: tap the gold wax seal, the envelope opens to a red velvet scene with carols playing, and the invitation card hangs as an ornament on the tree. Guests can view the invitation, see party details, RSVP on WhatsApp and browse a photo gallery.

It's a plain static site (no build step), so it runs on Vercel, Netlify or GitHub Pages as is.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole page: layout, styles and script |
| `bg-wide.jpg`, `bg-tall.jpg` | Backgrounds for wide screens (computers) and tall screens (phones) |
| `bg-wide-blur.jpg`, `bg-tall-blur.jpg` | Soft fills behind the backgrounds |
| `seal.png` | The gold laurel wax seal |
| `carols.mp3` | Music that starts when the seal is tapped |
| `gallery/` | Gallery photos (`g1.jpg`) and their small previews (`g1-t.jpg`) |

## Changing the party details

Open `index.html` and find the block that starts with `/* ===== Edit everything about the party here ===== */`. Everything guests read is set there: title, host, date, time, venue, dress code, schedule, gift exchange, RSVP WhatsApp number, contacts and gallery photos.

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

## Music credit

"Jingle Bells" by Kevin MacLeod (incompetech.com), licensed under CC BY 4.0. Keep the credit line in the page footer if you use this track.

## Deploying on Vercel

1. In Vercel, choose **Add New → Project** and import this GitHub repository.
2. Leave the framework preset as **Other** and the build settings empty.
3. Deploy. Every push to `main` then redeploys automatically.
