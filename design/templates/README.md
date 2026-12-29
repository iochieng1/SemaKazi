# Minimalist design templates

Static HTML and CSS templates for the SemaKazi redesign (#56). They are **not connected to the live site**: there is no JavaScript, and `semakazi-frontend` is unchanged.

Open `index.html` in a browser to see every screen at phone size.

| Template | Purpose |
| --- | --- |
| `home.html` | Landing page with search |
| `search.html` | Search results |
| `profile.html` | Public fundi profile |
| `request.html` | Client sends a job request |
| `register.html`, `login.html` | Sign up and log in |
| `dashboard-fundi.html` | Requests, photos and profile progress |
| `edit-profile.html` | Edit details and photos, with a saved message |
| `dashboard-client.html` | Client's sent requests |
| `states.html` | Loading, sending, success, form error, offline, expired login and empty states |

## Design rules

- **One accent.** Teal marks actions. Amber is only for stars and the logo underline.
- **White space and thin lines** separate content, instead of boxes and shadows.
- **One main action per section.** Others use the outlined button.
- **System fonts only**, so no font downloads.
- **Phone first.** Main controls are at least 44 px tall, and form text is 16 px.
- **Honest wording.** Endorsements are described as opinions, never as "verified".

Colours, spacing and components are all in `minimal.css`.

## Needed before these can go live

Some parts have no backend support yet:

- Photo upload, caption editing and thumbnails (#61)
- A fixed trade list (#58)
- Password reset (#57)
- Reporting a profile (#60)
- Search result pages, and a photo for each search result
- Endorsement counts on profiles
- Phone number checks, and conversion of `07…` to `254…` for WhatsApp

Ask a fluent Swahili speaker to check the trade names. The drawings in `img/` are placeholders for real job photos.
