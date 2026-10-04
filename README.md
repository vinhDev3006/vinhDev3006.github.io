# vinhDev3006.github.io

Personal site for **VinhDEV**, the developer name of Nguyễn Ngọc Vĩnh, published at https://vinhdev3006.github.io/.

It serves as:

- the **developer / marketing / support URL** for VinhDEV apps on the App Store and Google Play
- the host for [`app-ads.txt`](app-ads.txt), which must stay at the site root for AdMob ad verification
- a small personal portfolio

## Structure

```
index.html     single page (inline CSS + a little vanilla JS)
favicon.svg    site icon
app-ads.txt    AdMob authorized sellers file (do not move or rename)
images/        WebP photos in 800px and 1600px widths, plus og.jpg for link previews
```

No frameworks, no build step, no third-party requests. Edit `index.html` and push to `main`, and GitHub Pages deploys it automatically.

## Adding or replacing a photo

Export two WebP sizes so phones download the smaller one (example using ImageMagick):

```sh
magick photo.jpg -auto-orient -resize 800x800\> -strip -quality 72 images/photo-800.webp
magick photo.jpg -auto-orient -resize 1600x1600\> -strip -quality 72 images/photo-1600.webp
```

Then reference both in a `srcset`, following the existing `<img>` tags.

## Local preview

Open `index.html` directly in a browser, or run `python -m http.server` and visit http://localhost:8000.
