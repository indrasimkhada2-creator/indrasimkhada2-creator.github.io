# Ishan Simkhada: portfolio website

A free website hosted on GitHub Pages. Nothing here costs money except the domain name, which is optional.

## What's in this folder

| File or folder | What it is |
|---|---|
| `content.js` | **All the text on the site.** This is the only file you normally edit. |
| `index.html` | The design and layout (same layout as your Canva site). You rarely need to touch it. |
| `certs/` | Your certificate PDFs |
| `img/` | Your photo and certificate preview pictures |

## 1. Put the site online (free, about 10 minutes)

1. Make a free account at github.com. If your username is `ishansimkhada`, the site's free address will be `ishansimkhada.github.io`.
2. Select **New repository**. Name it exactly `<your-username>.github.io`, set it to **Public**, and create it.
3. On the new repository page, select **uploading an existing file**. Drag in **everything inside this folder** (not the folder itself), including the `certs` and `img` folders. Then select **Commit changes**.
4. Go to **Settings → Pages**. Under "Build and deployment", set Source to **Deploy from a branch**, set Branch to **main** and **/(root)**, then select **Save**.
5. Wait one or two minutes, then open `https://<your-username>.github.io`.

## 2. Edit the site later

1. Open `content.js` in your repository on github.com and select the pencil icon (Edit).
2. Change the text between the quotes. To add a project, certificate or involvement, copy one `{ ... }` block, paste it below and edit it. Keep the commas between blocks.
3. Select **Commit changes**. The live site updates in about a minute.

**To add a certificate:** upload the PDF into `certs/` and a preview image (a JPG screenshot works) into `img/certs/`. Then add a block to the `CERTIFICATES` list in `content.js` that points to both files.

**To swap in sharper photos:** the photos in `img/` were copied from Canva at small size. In Canva, open the Uploads panel, select the three dots on a photo, choose Download, then upload it to `img/` with the **same file name** (for example `hero-cutout.png` for the home-page photo, `edu-kmc.jpg` for Kathmandu Model College). Nothing else needs changing.

**To bring back the bright green buttons:** in `index.html`, near the top, change `--btn:#ece6d6` to `--btn:#c1ff72`.

**SEDS certificate:** its PDF is 22 MB, so the button links to Google Drive. In Drive, set that file to "Anyone with the link can view". If you'd rather host it here, upload it to `certs/` and change its `pdf:` line.

## 3. Connect your own domain (optional)

After you buy `ishansimkhada.com` (or get `ishansimkhada.com.np`):

1. In the repository go to **Settings → Pages → Custom domain**, type your domain and **Save**. GitHub adds a `CNAME` file for you.
2. At your domain provider's DNS settings, add these records:
   - Four **A** records for `@` pointing to `185.199.108.153`, `185.199.109.153`, `185.199.110.153` and `185.199.111.153`
   - One **CNAME** record for `www` pointing to `<your-username>.github.io`
3. After DNS updates (from a few minutes up to a day), tick **Enforce HTTPS** on the same Pages settings screen.

If you use Cloudflare, set those records to "DNS only" (grey cloud) while GitHub issues the HTTPS certificate.
