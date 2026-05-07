# healinsights

**Heal-insights.com** — Clinical profile website for **Dr. B. Ravinder Reddy**, MBBS, MS, FRCS (Edinburgh), FRCS (Glasgow). Consultant General Surgeon and Surgical Gastroenterologist at CARE Hospitals, Banjara Hills, Hyderabad.

## About

A single-page, fully responsive professional website featuring:

- Doctor profile and biography
- Specialties and surgical services
- Qualifications and professional memberships
- Research and academic work
- Online appointment request form
- Contact details

## Tech

Plain HTML / CSS / vanilla JS. No build step required. Single self-contained `index.html` file using Google Fonts (Cormorant Garamond + Inter).

## Local preview

Just open `index.html` in any browser, or serve locally:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deploy on GitHub Pages

1. Push this repository to GitHub.
2. Go to **Settings → Pages**.
3. Under "Build and deployment", choose **Deploy from a branch**.
4. Select branch **`main`** and folder **`/ (root)`**, then **Save**.
5. Your site will be live at `https://vijayams.github.io/healinsights/` in a minute or two.

## Custom domain (heal-insights.com)

1. In your domain registrar's DNS settings, add:
   - `A` records pointing to GitHub Pages IPs: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - A `CNAME` record for `www` pointing to `vijayams.github.io`
2. In the repo, add a file called `CNAME` containing just `heal-insights.com`.
3. In **Settings → Pages**, enter `heal-insights.com` as the custom domain and enable HTTPS.

## Contact

- **Phone:** +91-40-6810 6529
- **Email:** drbravinderreddy@gmail.com
- **Hospital:** CARE Hospitals, Banjara Hills, Road No. 1, Hyderabad — 500034, Telangana, India

---

© Heal-insights.com — Clinical profile of Dr. B. Ravinder Reddy. All rights reserved.
