# Ashworth Station

**A zombie survival shooter in your browser.** Hold the uptown platform at Ashworth Street while the trains pull in and the doors open onto more of them. Fifteen waves. You will lose. Your highest score is the record.

### [▶ Play now](https://auaggy.github.io/ashworth-station/)

Free, with nothing to install and no account. Plays on desktop, tablet and phone, and works offline after your first visit.

![Zombies and a conductor closing in on the platform](og-image.jpg)

## What you're up against

- **Five kinds of zombie.** Walkers, fast runners, crawlers at your feet, hulking brutes, and the conductor. When he raises his whistle, shoot him in the head or the others come running.
- **The deadly express.** When the horn sounds, a train that isn't stopping takes every zombie on or past the yellow line. It never hurts you, so lure them over.
- **Blackouts.** The lights fail in waves 7 and 12. Aim for the eyes.
- **The Last Train.** Wave 15 keeps unloading.

## What you've got

- **Three guns.** A precise pistol, a panic-button SMG and a pump shotgun. Headshots do the most damage and score extra.
- **Upgrades.** Pick one of three after every odd-numbered wave. They last for the run.
- **Express calls.** Your kills charge a meter. Fill it and you can send the train through yourself.
- **Badges.** Each time you clear wave 15 you earn a permanent perk, up to five, and a harder New Game+.

Ammo drops from bodies. You get three short pauses per wave.

## Controls

| | Desktop | Touch |
|---|---|---|
| Move | WASD, Shift to sprint | Left thumb |
| Aim | Mouse, right button for sights | Right thumb |
| Fire | Left button | FIRE, drag to aim |
| Jump / reload | Space / R | ▲ / RELOAD |
| Weapons | 1 2 3 | Tap a slot |
| Turn around | | TURN |
| Pick an upgrade | 4 5 6 | Tap a card |
| Call the express | E | Gold button |
| Pause | Esc | II |

**EASY** is gentler and the default on touch screens. **HERO** is the real game. If it's too dark, try BRIGHTER or HIGHLIGHT on the title or pause screen; LOOK changes aiming speed.

## Who made it

My seven-year-old son and I, on evenings and weekends. The crawlers, the wave count, the graffiti, the pause limit and the TURN button were his ideas, and his friends were the testers. AI agents wrote the code. I set the direction and decided what was ready to ship.

It's a personal project, built on my own time and equipment and unrelated to my employer.

## For developers

The game is one file, `index.html`, plus a local copy of Three.js. There's no build step, tracking or server. Scores and settings stay in your browser.

```sh
git clone https://github.com/AUAggy/ashworth-station.git
cd ashworth-station
python3 -m http.server 8000
```

Then open <http://localhost:8000/>. To run the tests, see [docs/TESTING.md](docs/TESTING.md).

MIT licensed: see [LICENSE](LICENSE). Three.js is also MIT: see [docs/VENDOR.md](docs/VENDOR.md).

*Built because a kid needed a game worth losing.*
