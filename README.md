# Divesh Kumar — Personal Website

Minimalist, motion-driven personal website for **Divesh Kumar** ([@missionjee](https://github.com/missionjee)).

## Highlights
- **Minimalist Motion Design**: Tactile pointer/touch-reactive surfaces, magnetic controls, ambient vector motion backdrop, and smooth scroll choreography with Tailwind CSS and GSAP.
- **Data-Driven Architecture**: Reads profile and milestone details from `profile.json` and project entries from `projects.json`.
- **Adaptive Theme**: Dark and light modes with persistent preference.

## Structure
```text
Divesh/
├── index.html        # Main website & motion engine
├── profile.json      # Profile, bio, and milestones data
├── projects.json     # Projects & utilities data
├── assets/           # Media assets
│   └── avatar.png
├── .gitignore
└── README.md
```

## Local Preview
```bash
python3 -m http.server 8080
```
Visit `http://localhost:8080`.
