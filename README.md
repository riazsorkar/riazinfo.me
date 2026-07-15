# riazinfo.me

Personal portfolio. Static HTML, no build step — `index.html` is the whole site.

## Local preview

Open `index.html` in a browser. That's it. For a local server:

```
npx serve .
```

## Deploy to GitHub Pages

1. Create a public repo named `riazinfo.me` on GitHub.
2. Push this folder to it:

   ```
   git init
   git add .
   git commit -m "Initial portfolio"
   git branch -M main
   git remote add origin https://github.com/riazsorkar/riazinfo.me.git
   git push -u origin main
   ```

3. Repo → **Settings** → **Pages** → Source: **Deploy from a branch**, Branch: **main** / **/ (root)**.
4. Under **Custom domain**, enter `riazinfo.me` and save. The `CNAME` file in this repo already declares it.
5. Wait for **Enforce HTTPS** to become checkable (needs DNS below to resolve first), then tick it.

## DNS at Namecheap

Domain List → `riazinfo.me` → **Manage** → **Advanced DNS**. Delete the default
parking records, then add:

| Type       | Host | Value                   |
| ---------- | ---- | ----------------------- |
| A Record   | @    | `185.199.108.153`       |
| A Record   | @    | `185.199.109.153`       |
| A Record   | @    | `185.199.110.153`       |
| A Record   | @    | `185.199.111.153`       |
| CNAME      | www  | `riazsorkar.github.io.` |

DNS propagation takes 30 minutes to a few hours. Check progress with:

```
nslookup riazinfo.me
```

## Before going live

Content, hero photo, and résumé are all in place.

`riaz.jpg` is a 400×400 crop. To swap it, keep it square and face-centred — the hero
renders it in a circle. If the file is ever absent the hero falls back to an "SR"
initials circle rather than a broken image.

`resume.pdf` is linked from the hero with `download`. Re-export it here whenever the
CV changes — nothing regenerates it automatically.

Also worth checking: the three project cards all point at the GitHub profile rather
than individual repos. Swap in the real repo URLs (and the rental platform's live
demo) once they're public.
