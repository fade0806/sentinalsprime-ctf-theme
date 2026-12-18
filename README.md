# SentinalsPrime CTF Theme

Full CTFd theme. The folder name is the theme name: `sentinalsprime`.

Based on the CTFd 3.8.9 core theme with SentinalsPrime UI customizations. Routes and links are identical to the official core theme (and to SentinalsPrime × Arachnid).

```bash
cd ~/CTFd/CTFd/themes
rm -rf sentinalsprime
git clone https://github.com/fade0806/sentinalsprime-ctf-theme.git sentinalsprime
cd sentinalsprime
yarn install
yarn build
```

Restart CTFd, then choose **sentinalsprime** in Admin → Config → Theme.

## Notes
- Institutional styling: SentinalsPrime hosts, Military College of Signals (NUST) is the college. Navy ground, NUST blue actions, gold rule, MCS crimson mark.
- All navigation, auth, scoreboard, challenges, and profile routes use standard CTFd `url_for` endpoints.
- After pulling updates, re-run `yarn install` (if package.json changed) and `yarn build`.
