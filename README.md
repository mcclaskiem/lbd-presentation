# Lewy Body Dementia — EMS Clinical Considerations

A modern, animated web presentation built with [Reveal.js](https://revealjs.com/) for a paramedic class. Covers LBD overview, diagnostic criteria, comparison with other dementias, and critical EMS considerations including fatal medication contraindications.

## Slides

1. Title
2. What Is LBD?
3. Pathophysiology
4. Four Cardinal Features (McKeith Criteria)
5. LBD vs. Alzheimer's Disease
6. LBD vs. Parkinson's Disease Dementia
7. LBD vs. Vascular Dementia
8. EMS Scene Size-Up
9. Autonomic Instability
10. Medication Sensitivities *(critical)*
11. Psychiatric Symptoms & Behavioral Management
12. Transport & Hospital Handoff
13. Key Takeaways
14. References & Resources

## Running Locally

No build step or Node.js required — Reveal.js loads from CDN.

**Option A — Python (built into macOS):**
```bash
python3 -m http.server 8080
```
Then open [http://localhost:8080](http://localhost:8080)

**Option B — VS Code Live Server extension:**
Install "Live Server" by Ritwick Dey, then click **Go Live** in the status bar.

**Option C — npx:**
```bash
npx serve .
```

## Keyboard Controls

| Key | Action |
|-----|--------|
| `→` / `Space` | Next slide / fragment |
| `←` | Previous slide |
| `↓` | Next slide in vertical stack |
| `Esc` | Slide overview |
| `F` | Fullscreen |
| `S` | Speaker notes window |

## Deployment (Netlify)

Push to GitHub and connect the repo in Netlify. No build command needed — set publish directory to `.` (a single dot). The included `netlify.toml` handles this automatically.

Every `git push origin main` triggers an automatic redeploy.
