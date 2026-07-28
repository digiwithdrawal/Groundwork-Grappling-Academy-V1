# Groundwork Grappling Academy — iPhone PWA v3

An iPhone-first BJJ and wrestling learning app with a white/navy design, optional dark mode, offline support and local progress storage.

## Included in this build

- 258 structured BJJ, wrestling, strategy and physical-preparation lectures
- Expanded lecture format: objective, mechanics, timing, steps, mistakes and connected options
- Adaptive lesson unlocking and category-specific skill levels
- Multiple-choice quizzes with three attempts, correct/wrong sound feedback and spaced review
- 258 topic-linked drills plus eight guided foundation sessions with explanations, step-by-step instructions, spoken prompts and completion credit
- Knowledge-rank dashboard from Beginner through belt-colored knowledge milestones
- Voice settings: automatic, preferred male/female voice, installed voice selection and speed control
- Light, dark and system appearance modes
- Vibration and sound toggles
- Local backup and restore
- Installable/offline Progressive Web App

The knowledge belt is an educational progress indicator only. Actual BJJ belts must be awarded by a qualified instructor.

## Run locally

From this folder:

```bash
python -m http.server 8080
```

Open `http://localhost:8080`.

## Test on iPhone through GitHub Pages

1. Create a GitHub repository.
2. Upload all files from this folder to the repository root.
3. Open **Settings → Pages**.
4. Choose **Deploy from a branch**, select `main` and `/root`, then save.
5. Open the GitHub Pages address in Safari on iPhone.
6. Tap **Share → Add to Home Screen**.

Existing v1 local progress is migrated automatically when the same site address is used.


## Mobile focus

The interface intentionally avoids notebooks, drawing tools, voice notes and long-form text entry. The main flow is Today → Academy → Drill → Strategy → Progress, with one-tap Favorite and Review Later controls. Each lecture includes a matching drill and public YouTube search links for technique demonstrations and competition examples.
