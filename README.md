# MyCloset

A rom-com styled digital wardrobe: sign in, closet with AI tagging, daily outfits by weather and occasion, style profile and wear diary.

Everything is in `index.html`.

## Where features work

| Feature | Published as a Claude artifact | Opened anywhere else (e.g. GitHub Pages) |
|---|---|---|
| Sign in | Claude account | Button only, no account |
| Database | Private per user | None, nothing is saved |
| AI tagging, AI stylist, style column | Yes | No (outfits use a built-in rule-based picker) |
| Weather lookup | Yes | No, set it by hand |

Running it standalone with saving and AI needs its own backend (auth, database, a vision model and a weather API).
