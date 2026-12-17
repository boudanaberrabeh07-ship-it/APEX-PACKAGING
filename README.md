# APEX PACKAGING — Corporate Website

Premium multilingual corporate website for the APEX PACKAGING corrugated cardboard packaging project in Hassi Bahbah, Djelfa, Algeria.

## Stack
- React 18 + TypeScript + Vite
- Tailwind CSS foundation with custom responsive design system
- Lucide icons
- French (default), English and Arabic with RTL support

## Local development
```bash
npm install
npm run dev
```

## Production build
```bash
npm run build
npm run preview
```

## GitHub Pages deployment
The workflow in `.github/workflows/deploy.yml` builds and deploys the site on pushes to `main`.
In the repository, open **Settings → Pages** and set **Build and deployment → Source** to **GitHub Actions**.

The Vite base path is configured for the repository name: `/APEX-PACKAGING/`.

## Important business-status note
APEX PACKAGING is in its pre-launch and development phase. The website deliberately describes production processes as planned capabilities. It does not claim current factory operation, confirmed production capacity, certifications, or guaranteed delivery times.

## Inquiry form
The inquiry form validates required fields and opens the visitor's default email application with the inquiry pre-filled. It does **not** transmit data to a server. For automatic form delivery, connect a backend endpoint or a form service and configure spam protection before launch.

## Contact
- Email: boudanaberrabeh07@gmail.com
- Phone / WhatsApp: +213 676 173 035
- Location: Hassi Bahbah, Djelfa, Algeria
