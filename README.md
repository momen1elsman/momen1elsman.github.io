# Moamen Mohamed - portfolio site

Static site, plain HTML, CSS and JavaScript. No build step, no frameworks, no external requests,
no analytics. Every page works from a local folder or any static host.

## Pages

| File | What it is |
| --- | --- |
| `index.html` | Home: hero, at-a-glance numbers, about, skills, projects, training, certifications, contact |
| `soc-detection-lab.html` | Case study: SOC Detection Lab (Splunk, SPL, Sigma, MITRE ATT&CK) |
| `fortigate-firewall-lab.html` | Case study: FortiGate Firewall Lab (GNS3, VMware, policies, NAT, logs) |
| `vsftpd-exploitation-lab.html` | Case study: VSFTPD 2.3.4 Exploitation Lab |
| `404.html` | Not-found page for GitHub Pages |
| `assets/cv/` | The two CVs, served by the "Download CV" buttons |
| `assets/img/` | Screenshots from the three lab repositories, favicon, social preview image |

## Preview locally

Open `index.html` in a browser, or from this folder run:

```
python3 -m http.server 8000
```

then visit http://localhost:8000

## Deploy to GitHub Pages

1. Sign in to GitHub as `momen1elsman`.
2. Create a new **public** repository named `momen1elsman.github.io`
   (a repository named `portfolio` also works, the URL becomes `https://momen1elsman.github.io/portfolio/`).
3. In the empty repository choose **uploading an existing file** and drag in everything from this
   folder: `index.html`, the three case-study pages, `404.html`, `robots.txt`, `.nojekyll`,
   `README.md`, and the `assets` folder with its subfolders.
4. Commit the files.
5. Go to **Settings -> Pages**, set **Source** to *Deploy from a branch*, branch `main`,
   folder `/ (root)`, then **Save**.
6. Wait one to two minutes. The site is live at `https://momen1elsman.github.io/`.

The `.nojekyll` file stops GitHub from running Jekyll over the folder. If your upload tool skips
hidden files, create it by hand: **Add file -> Create new file**, name it `.nojekyll`, leave it empty.

## After the first deploy

The social preview image is referenced with a relative path so the site works from any URL. Once the
final URL is known, do two things in all four HTML pages:

1. Set `og:image` and `twitter:image` to the absolute URL, for example
   `https://momen1elsman.github.io/assets/img/og-image.png`.
2. Add `<link rel="canonical" href="https://momen1elsman.github.io/">` in the `<head>`.

## Editing

- Text lives directly in the HTML files, in plain tags.
- Colours, spacing and layout are CSS variables at the top of `assets/css/style.css`.
- Images are already sized for the web. Keep new screenshots under about 1400px wide.
- Keep the "team project" wording on the SOC Detection Lab: it was the NTI graduation project and
  the page states which part was his.
