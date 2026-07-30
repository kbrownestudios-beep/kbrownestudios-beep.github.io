# Kevin Browne Studios Portfolio

This folder is ready to upload to GitHub Pages.

## What's Included

- `index.html` - the portfolio page
- `styles.css` - the site styling
- `assets/header-background.jpg` - temporary hero image from the WordPress export
- `assets/mona-sans.ttf` - local font file
- `assets/tayto.mov` - Tayto campaign video
- `assets/hennessy-results.png` - Hennessy results image
- `assets/hse-hepc-social.mp4` - HSE Hepatitis C campaign video
- `assets/hse-hepc-*.jpg` - HSE Hepatitis C campaign creative examples
- `assets/hse-hepc-results.png` - HSE Hepatitis C campaign results image
- `assets/hse-hiv-results.png` - You, Me & HIV campaign results image
- `assets/hse-hiv-organic.mp4` - You, Me & HIV organic campaign video
- `assets/hse-drugs-video.mp4` - Drugs.ie campaign video
- `assets/hse-drugs-*.jpg` - Drugs.ie static creative examples
- `assets/hse-drugs-results.png` - Drugs.ie results image
- `assets/jack-daniels-district.mp4` - Jack Daniel's x District campaign video
- `assets/jack-daniels-results.png` - Jack Daniel's x District results image
- `.nojekyll` - tells GitHub Pages to serve this as a plain static site

## Hennessy Video Note

The Hennessy video is not included in this folder because it is 111 MB. GitHub blocks normal repository files at 100 MB.

Use this free route instead:

1. Create the GitHub repository.
2. Upload this site folder to the repository.
3. Create a GitHub Release.
4. Attach the Hennessy video to the Release.
5. Copy the release asset URL.
6. In `index.html`, replace:

```text
HENNESSY_RELEASE_VIDEO_URL_HERE
```

with the release asset URL.

GitHub's release assets can be under 2 GiB per file, so the 111 MB video fits there.

## Publishing With GitHub Pages

1. Create a GitHub account if needed.
2. Create a new public repository.
3. Upload all files in this folder to the repository.
4. Go to `Settings`.
5. Go to `Pages`.
6. Under `Build and deployment`, choose:
   - Source: `Deploy from a branch`
   - Branch: `main`
   - Folder: `/root`
7. Click `Save`.
8. Wait a minute or two for GitHub to publish the site.

Your site URL will look like:

```text
https://YOUR-USERNAME.github.io/YOUR-REPOSITORY-NAME/
```

## Later Improvements

- Replace the temporary hero image with a real portrait, campaign still, or brand image.
- Compress videos for faster page loads.
- Add the rest of the project case studies.
- Replace the placeholder contact email with the real one.
