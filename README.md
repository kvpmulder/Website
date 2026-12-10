# kevinpmulder.com (Jekyll site for GitHub Pages)

## Where to edit
- **News**: one file per item in `_posts/`, named `YYYY-MM-DD-short-title.md`. Copy an existing file, change the date in the name, the title, the optional `link`, and the text. Newest items appear on the home page automatically.
- **Publications**: `_data/publications.yml`. Copy a block and change the fields; the page groups by year and bolds your name.
- **Home text**: `index.md` (photo slots listed at the top of the file).
- **CV**: `cv.md` (simple tables). **Code**: `code.md`. **Links**: `_data/links.yml`.
- **Photos**: put images (JPG, about 1600 px wide) in `assets/img/` and fill in `image:` in `_data/photos.yml`, e.g. `image: "/assets/img/salamandra.jpg"`.
- **Contact details**: `_config.yml`. **Colours and fonts**: top of `assets/css/style.css`. **Menu**: `_data/navigation.yml`.

You can edit any of these straight on github.com (open the file, click the pencil, "Commit changes"). The site rebuilds itself in about a minute.

## Publish on GitHub Pages (one time, about 15 minutes)
1. Create a free account at github.com if you don't have one.
2. Click **New repository**. Name it e.g. `website`, set it to **Public**, and create it.
3. On the empty repository page, click **uploading an existing file**. Drag in everything inside this `website` folder (the files *and* the `_data`, `_layouts`, `_includes`, `_posts` and `assets` folders), then **Commit changes**.
4. Go to **Settings → Pages**. Under "Build and deployment", choose **Deploy from a branch**, branch **main**, folder **/ (root)**, and **Save**.
5. After a minute or two the site is live at `https://<your-username>.github.io/website/`. It may look unstyled there until step 6 is done; that is expected.

## Preview address vs. your own domain
While testing at https://kvpmulder.github.io/Website/, `_config.yml` has `baseurl: "/Website"`.
Before switching to www.kevinpmulder.com:
1. In `_config.yml`, set `baseurl: ""`.
2. Create a file named `CNAME` (no extension) in this folder containing one line: `www.kevinpmulder.com`.
3. Commit and push, then enter the domain under Settings → Pages.

## Point www.kevinpmulder.com at it
6. Still in **Settings → Pages**, under **Custom domain**, type `www.kevinpmulder.com` and **Save**. (The `CNAME` file in this folder already contains it.)
7. Log in where you bought the domain and open its **DNS settings**. Remove the records that point to IM Creator, then add:
   - `CNAME` record: host `www`, value `<your-username>.github.io`
   - Four `A` records for the bare domain (host `@`): `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - Optional `AAAA` records (host `@`): `2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153`, `2606:50c0:8003::153`
8. DNS changes take from a few minutes up to 24 hours. When the check in **Settings → Pages** turns green, tick **Enforce HTTPS**.
9. Once the new site works, you can cancel the IM Creator site. Keep paying for the domain itself.

Official guide: https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site

## Preview locally (optional)
`gem install jekyll` then `jekyll serve` in this folder, and open http://localhost:4000.
