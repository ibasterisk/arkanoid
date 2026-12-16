# 🧱 iBasterisk RETRO ARKANOID

[![Slovenčina](images/sk.png)](README.md) | [![English](images/en.png)](README_EN.md)

Retro arkádová hra v HTML5 Canvas, JavaScripte a CSS.

🎮 **Hrajte online:** https://arkanoid.ibasterisk.eu

**[HTTP · 3088](http://127.0.0.1:3088)** · [`static/js/game.js`](static/js/game.js) · [`docker-compose.yml`](docker-compose.yml)

Kliknite na Štart a medzerníkom vypustite loptičku. Šípkami pohybujte plošinkou.

![🧱 iBasterisk RETRO ARKANOID](images/preview.jpg)

## Funkcie
- 8 herných úrovní
- Skóre, životy a uložený rekord
- Bonusy: širšia plošinka, pomalá loptička, extra život
- Slovenčina a angličtina
- Retro zvuky a responzívny dizajn
- Ovládanie myšou, klávesnicou a dotykom

## Inštalácia

Vyžaduje Docker Engine a Docker Compose.

1. Naklonujte repozitár: `git clone https://github.com/ibasterisk/arkanoid.git`
2. Prejdite do adresára: `cd arkanoid`
3. Vytvorte konfiguráciu: `cp .env.example .env`
4. Spustite hru: `docker compose up -d --build`
5. Otvorte: http://localhost:3088

## Konfigurácia

Port nastavíte v súbore `.env` pomocou `ARKANOID_PORT=3088`.

Po zmene konfigurácie spustite `docker compose up -d`.

## Ovládanie

- Šípky alebo A/D: pohyb plošinky
- Myš: ovládanie plošinky
- Kliknutie do hry: aktivácia myši a vypustenie loptičky
- Medzerník: vypustenie loptičky alebo pauza
- Dotyk: ovládanie na mobile

Pri použití klávesnice sa plošinka nevracia pod kurzor.

## Úpravy hry

- `index.html`: štruktúra stránky
- `static/css/style.css`: dizajn a responzivita
- `static/js/game.js`: herná logika, levely a preklady
- `static/img/favicon.svg`: ikona
- `nginx.conf`: konfigurácia webservera
- `docker-compose.yml`: Docker konfigurácia

Po úprave spustite `docker compose up -d --build`.
V prehliadači obnovte stránku pomocou Ctrl + F5.

## Docker príkazy

- Stav: `docker compose ps`
- Logy: `docker compose logs --tail=50`
- Reštart: `docker compose restart`
- Zastavenie: `docker compose down`
- Aktualizácia: `docker compose up -d --build`

## HTTPS

Pre verejné nasadenie použite reverzný proxy server
s platným TLS certifikátom, napríklad Let's Encrypt.

## Technológie

HTML5 Canvas, JavaScript, CSS3, Docker, Nginx.

## 🔄 Kontrola a aktualizácia

V adresári projektu skontrolujte stav a uložte prípadné lokálne úpravy pred stiahnutím zmien.

```bash
docker compose config -q
docker compose ps
git status
git pull --ff-only origin main
docker compose up -d --build
docker compose logs --tail=30
```

## Autor

iBasterisk — https://ibasterisk.eu
