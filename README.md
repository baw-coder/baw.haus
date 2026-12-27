# baw.haus

Portfolio site for Blake Austin Walter. Plain HTML, CSS and a little JavaScript: no framework, no build step. Cloudflare serves everything in `public/`, through a small Worker (`src/worker.js`) that keeps the site out of search indexes.

## What's where

```
wrangler.jsonc        Cloudflare settings (the Worker name must match the dashboard)
src/worker.js         Public asset routing and headers that keep search engines out
public/index.html     The whole page, in commented blocks
public/css/style.css  Colors, type and spacing (edit :root at the top)
public/js/main.js     Opening projects, project links, video button, image viewer
public/fonts/         Jost light, medium and semibold, hosted with the site (free; license in OFL.txt)
public/img/<project>/ Images, one folder per project
                       Hero film is hosted on Vimeo
public/cv/            CV PDF (add blake-austin-walter-cv.pdf here)
public/img/ui/share.jpg  The picture shown when the link is shared (LinkedIn, Slack, iMessage)
public/robots.txt     Blocks AI crawlers
public/spotlight/     The spotlight page (3D objects and the walk through paintings), on its own: one HTML file, three.js and its images
```

## Editing the page

Each section of `index.html` starts with a comment like `<!-- BLOCK: project | One North Quay -->`. To reorder, cut a whole block (from its comment down to its closing `</article>`) and paste it elsewhere.

To add a project, copy any project block and change:

- `id="..."`: a short name with hyphens. It becomes the project's link, for example `baw.haus/#one-north-quay`. Match the `-body` and `-gallery` IDs in the title button's `aria-controls`.
- The main image in `<figure class="project-image">`. It fills the wide 2/3 column: a strip in the list, the whole picture when the project opens. Set `style="--ratio: 1600 / 1200"` on the figure to the image's width and height. To choose which part shows in the strip, add `style="object-position: 50% 80%"` to the `<img>` (left-right %, top-bottom %).
- The title and the description in `<div class="project-text">`. Each project has only these two pieces of text. The description's first line (`project-blurb`) shows in the list; start it with your role in bold, `<strong>Facade lead.</strong>`, and say where the project is in the sentence after it.
- The rest of the description and the facts in `<div class="project-body">`, which shows when the project opens.
- The images under it in `<div class="project-gallery">`, as rows (see below).

### Images under a project

Each `<div class="g-row">` is one line of pictures. Pictures in a row share a height and split the wide column by their shape, so one picture fills it, two share it, three share it, and so on. Every row starts at the left edge; a picture too tall for the window gets narrower rather than sitting centered. Mix rows however you like.

```html
<div class="g-row">
  <figure class="tile" style="--r: 1600 / 1067">
    <a class="zoom" href="img/project/file.jpg"><img src="img/project/file.jpg" alt="What the image shows" loading="lazy"></a>
    <figcaption class="credit">Image: Who made it</figcaption>
  </figure>
  <p class="note">A short annotation. It sits in the narrow column.</p>
</div>
```

`--r` is the picture's width / height in pixels. A `<p class="note">` at the end of a row adds an annotation in the narrow column, level with the project text and the foot of its pictures. Gray hatched boxes (`<div class="tile ph">`) mark pictures still to add.

Image credits go in `<figcaption class="credit">` inside the image's figure. They appear on hover or keyboard focus, and are hidden on touch devices (phones and tablets). Clicking an image opens its full-size viewer on supported browsers, including phones. Leave the line out for your own work.

Type is four styles in one color, set at the top of `css/style.css`: `--heading`, `--body`, bold body (`<strong>`, weight `--bold`) and `--caption`, all in `--text`. Headings and body text grow with the window.

The page runs on one grid: a wide column (2/3) and a narrow one (1/3). Projects and contact put the picture in the wide column; the hero flips it; the CV's third column lines up with the project text. The gap between columns is `--gap`, the page edges `--gutter`.

Every gap in the work list is one size, `--space` at the top of `css/style.css`: between pictures side by side, between rows of pictures, and between one project and the next. Change that one value and they all follow. (`--space-s`, `-m` and `-l` only separate whole sections: hero, work, CV, contact.)

The darkness of the background is `--bg-darken` at the top of `css/style.css` (0 = full color, 1 = black).

## Images and video

- Images: JPEG, about 2,000 px on the long edge, quality about 80. Name files by what they show (`one-north-quay-public-realm.jpg`), never by internal document names.
- Only use images that are already public, and credit them.
- Hero film: Vimeo video `669177184` is embedded directly in a responsive iframe with standard playback controls. To change it, update the iframe `src` and fallback Vimeo link in `public/index.html`. In Vimeo, enable embedding for baw.haus; if the video is unlisted, use Vimeo's complete embed URL including its privacy hash.
- Each file must be under 25 MiB (Cloudflare's limit).

## Public availability

The website is open to anyone with the URL, without a password. The old login
form, cookie and password fingerprint were removed from `src/worker.js`.
If a `SITE_PASSWORD` secret remains in Cloudflare Worker settings, it can be
deleted: this code no longer reads it.

The site requests that search engines exclude its content, but **noindex does
not provide privacy or access control**. The GitHub repository is public too.
Use access controls if any material must genuinely remain confidential.

## Putting it online (Cloudflare)

1. In Cloudflare: Workers & Pages → Create application → Get started next to Import a repository.
2. Choose GitHub, then `baw-coder/baw.haus`.
3. Name the Worker `baw-haus` (it must match `name` in `wrangler.jsonc`), then Save and Deploy.
4. The site appears at a `workers.dev` address you can share.

After that, every change pushed to `main` goes live automatically.

## Using baw.haus as the address

Worker → Domains & Routes → Add → Custom Domain → `baw.haus`. Cloudflare can't add it while an old CNAME record for that name exists, so delete the Squarespace records first. Don't touch the MX records: they run your email.

## Search visibility and privacy

HTML meta robots and the Worker HTTP header both specify
`noindex, nofollow, noimageindex, noarchive, nosnippet`. Search engines are
allowed in `robots.txt` so they can see those noindex instructions; selected
AI crawlers are disallowed.

These directives are requests to compliant crawlers, **not an absolute
guarantee** that a URL or content will never be found, recorded or shared.
Some applicant-tracking or automated evaluation systems may also be prevented
from reading the site due to the AI crawler restrictions. A live share preview
may still be generated by services that use Open Graph metadata.

To connect the custom domain: Cloudflare Workers & Pages → `baw-haus` →
Settings → Domains & Routes → Add Custom Domain → `baw.haus`. Remove only any
conflicting obsolete website DNS record; preserve email-related records.


## North Quay publication images

The homepage includes a featured North Quay Life Sciences KPF book section
with three images now present in `public/img/one-north-quay/`, loaded lazily:

- `north-quay-book-cover.webp`
- `north-quay-book-facade-strategy.webp`
- `north-quay-book-vertical-laboratory.webp`

The images can be uploaded using GitHub's **Add file → Upload files** interface.
The dark Jost design, project gallery and existing no-index configuration remain
unchanged. The author must check that the KPF publication imagery is cleared
for public portfolio use.
