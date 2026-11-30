# Dipanshu Sharma — Personal Portfolio

Static, responsive portfolio prepared for GitHub and Vercel. It uses a single `index.html` entry point, so it does not require a Next.js build or framework preset.

## Included assets

- `images/dipanshu-sharma.jpg` — the provided navy-blazer portrait, converted to JPEG for the existing site loader.
- `certificates/` — all 32 original certificate PDFs, renamed to match the portfolio's certificate links.
- `cv/` — add your CV as `dipanshu-sharma-cv.pdf` before using the Download CV link.

## Run locally

Install Node.js, open this folder in a terminal, then run:

```bash
npm run dev
```

Open the local URL printed in the terminal (usually `http://localhost:3000`). The first run uses `npx` to fetch the lightweight `serve` utility if it is not already cached.

## Deploy on Vercel

1. Extract this ZIP. The `index.html`, `package.json`, and `vercel.json` files must be at the repository root (not inside another nested folder).
2. Create a GitHub repository and upload the **contents** of this folder.
3. In Vercel, choose **Add New → Project**, import that GitHub repository.
4. Set **Framework Preset** to **Other**.
5. Set **Build Command** to `npm run build` and **Output Directory** to `.` (or leave the output directory blank if Vercel detects the static root automatically).
6. Click **Deploy**. Future pushes to the connected branch will trigger deployments automatically.

## Add your CV

Copy your CV PDF to `cv/dipanshu-sharma-cv.pdf`, commit it, and push to GitHub. The existing Download CV link will then work.

## Notes

- The Analytics Lab uses demonstration/sample data, not claimed client results.
- Social profile links remain placeholders until real URLs are supplied.
- The contact form uses an email fallback; no third-party email service or secret API key is required.


## Complete certificate library

The `certificates/` directory contains the original certificates plus 15 additional
non-duplicate certificates. The portfolio gallery in `index.html` includes the
expanded certificate list. `certificates/additional-certificates-catalog.json`
provides metadata for the 15 additional certificates.

This archive includes the existing CV and image folders as well as the original
Vercel and npm configuration files. No deployment is initiated by downloading
or extracting this archive.
