# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a modern, animated web presentation about Lewy Body Dementia (LBD) designed for paramedic education. The presentation covers LBD overview, diagnostic criteria, comparison with other dementias, and critical EMS considerations including fatal medication contraindications.

The presentation is built with Reveal.js and uses markdown files for slide content, making it easy to maintain and update.

## Architecture and Structure

The presentation follows a standard Reveal.js structure with:
- `index.html` - Main presentation file that loads Reveal.js and includes slide content via markdown files
- `slides/` directory - Contains individual markdown files for each slide
- `css/custom.css` - Custom styling for the presentation
- `netlify.toml` - Configuration for Netlify deployment

## Key Features

- Uses Reveal.js v5.1.0 from CDN for presentation functionality
- All slide content is stored in separate markdown files in the `slides/` directory
- Custom CSS styling with a color scheme optimized for medical education
- Responsive design that works on various screen sizes
- No build step or Node.js required - runs directly in browser

## How to Run Locally

No build step required - the presentation loads from CDN.

**Option A - Python (built into macOS):**
```bash
python3 -m http.server 8080
```
Then open [http://localhost:8080](http://localhost:8080)

**Option B - VS Code Live Server extension:**
Install "Live Server" by Ritwick Dey, then click **Go Live** in the status bar.

**Option C - npx:**
```bash
npx serve .
```

## Development Workflow

- Edit individual slide content in the `slides/` directory using markdown
- Modify styling in `css/custom.css`
- The main presentation structure is in `index.html`
- No build process required - changes are immediately visible

## Key Files and Components

- `index.html` - Main presentation file that loads slides from markdown files
- `slides/*.md` - Individual slide content files (14 total slides covering all topics)
- `css/custom.css` - Custom presentation styling with medical color scheme
- `netlify.toml` - Deployment configuration for Netlify

## Deployment

The presentation is deployed to Netlify automatically on every push to the main branch. The deployment configuration in `netlify.toml` specifies:
- Publish directory: `.`
- No build command needed

## Key Topics Covered

1. What is LBD?
2. Pathophysiology
3. Four Cardinal Features (McKeith Criteria)
4. Comparison with Alzheimer's, Parkinson's Disease Dementia, and Vascular Dementia
5. EMS Scene Size-Up
6. Autonomic Instability
7. Medication Sensitivities (CRITICAL - antipsychotic contraindications)
8. Behavioral Management
9. Transport & Hospital Handoff
10. Key Takeaways

## Important Safety Information

The presentation emphasizes critical safety considerations for EMS providers:
- Antipsychotics like Haloperidol (Haldol) can cause fatal neuroleptic sensitivity reactions in 40-50% of LBD patients
- Safe alternatives like Ondansetron (Zofran) are recommended for antiemetic use
- Autonomic instability with orthostatic hypotension and QTc sensitivity is a major concern
- Visual hallucinations and fluctuating cognition are hallmark features