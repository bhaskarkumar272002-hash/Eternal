# Soul Forge (Eternal)
Anime "System"-style fitness app. One self-contained `index.html` (no build step).
Your data stays on your device (localStorage). Use Config → Backup to save/restore your journey as JSON.

## Run in Termux
    pkg install python git
    cd Eternal && python -m http.server 8080
    # open http://localhost:8080 in Chrome

## Push to GitHub
    git init
    git add .
    git commit -m "Soul Forge"
    git branch -M main
    git remote add origin https://github.com/bhaskarkumar272002-hash/Eternal.git
    git push -u origin main
(Use a GitHub personal access token as the password.)
Then Settings -> Pages -> Deploy from branch `main` / root. Open https://bhaskarkumar272002-hash.github.io/Eternal/

## Notes
- Selfie check = on-device photo statistics, not diagnosis. Horoscopes are entertainment.
- Weight/biceps timelines are estimates; consult a doctor for extreme goals.
- "Fresh" tab needs internet.
