# VHF GMDSS trener

Statična spletna stran za pripravo na izpit **VHF GMDSS** (Uprava RS za pomorstvo, Koper):

- **Gradivo** – pogoji izpita po Pravilniku o upravljanju s čolni, uradni izpitni program (čl. 24) s povezavami na poglavja, 7-dnevni učni načrt, snov po treh izpitnih predmetih (tudi osnove radiotelefonije: valovi, oddajnik/sprejemnik, akumulatorji; radiotelegrami, MSI, SMCP), predloge glasovnih sporočil v angleščini in slovenščini, kartica številk (z gumbom za tisk/PDF)
- **Simulator** – VHF DSC postaja s 33 scenariji v naključnem vrstnem redu in gumbom Naključni (MAYDAY za požar, eksplozijo, potapljanje, človeka v morju, nasedanje, trčenje, nevarno odnašanje, prevračanje in zapuščanje plovila, lažni alarm, PAN PAN in zdravniški nasvet, SECURITE, rutinski, radio check, skupinski in prejeti klic, prejem alarma, MAYDAY RELAY, test in nastavitve postaje), način Učenje in Izpit
- **Testi** – 297 vprašanj; po napačnem odgovoru pokaže tvoj in pravilni odgovor z razlago, naključni testni izpit (30 vprašanj, 10 iz vsakega predmeta), ponavljanje napačnih
- **Ustni del** – 97 kartic z vzorčnimi odgovori (od tega 54 vprašanj iz dodatka k skripti s tečaja)

Vse je v eni datoteki `index.html`, brez strežnika in brez zunanjih knjižnic. Na telefonu jo lahko dodaš na začetni zaslon in deluje tudi brez povezave.

## Objava na GitHub Pages

Repozitorij mora biti **javen** (GitHub Pages je za zasebne repozitorije na brezplačnem računu nedostopen).

1. Spremembe zgradi in objavi:
   ```bash
   python build.py
   git add -A
   git commit -m "Posodobi gradivo in vprašanja"
   git push origin main
   ```
2. Prvič: na GitHubu **Settings → Pages → Build and deployment → Source: Deploy from a branch**, branch `main`, mapa `/ (root)` → *Save*.
3. Po 1–2 minutah je stran na `https://<uporabnik>.github.io/vhf-gmdss/` (stanje gradnje: zavihek **Actions** → »pages build and deployment«).
4. Vsak nadaljnji `git push` stran samodejno posodobi. Če na telefonu vidiš staro verzijo, stran enkrat osveži (service worker najprej poskusi omrežje).

Mapa `data/` (izvorni PDF-ji s tečaja) je v `.gitignore` in se ne objavi — vsebuje avtorsko gradivo in osebne kontakte predavatelja.

Neposredne povezave na zavihke: `#gradivo`, `#simulator`, `#test`, `#ustni`.

## Urejanje gradiva

Gradivo je v `src/gradivo.md` (navaden Markdown). Po spremembi zgradi stran znova:

```bash
pip install markdown
python3 build.py
```

Skripta vstavi gradivo v `src/template.html`, zapiše `index.html` in osveži verzijo offline predpomnilnika v `sw.js`. Simulator, vprašanja in kartice so v `<script>` delu `src/template.html` (seznama `Q` in `ORAL`, scenariji v `SC`). Vprašanje je oblike `[predmet, vprašanje, [pravilen, napačen, napačen, napačen], razlaga]`; predmet 1 = pravila o radijski službi, 2 = osnove radiotelefonije, 3 = delo na postaji.

## Struktura

```
index.html            zgrajena stran (to streže GitHub Pages)
sw.js                 offline predpomnilnik (zgrajen)
manifest.webmanifest  namestitev na telefon
icon.svg              ikona
build.py              gradnja index.html iz src/
src/gradivo.md        besedilo gradiva
src/template.html     postavitev, simulator, testi, kartice
src/sw.js             predloga za sw.js
```

## Opozorilo

Gradivo in simulator sta pripomoček za učenje. Simulator je splošna DSC postaja in se razlikuje od naprave na izpitu; postopki sledijo priporočilom ITU/IMO. Pred izpitom preveri aktualne informacije pri Upravi RS za pomorstvo ([SPOT](https://spot.gov.si/sl/dejavnosti-in-poklici/dovoljenja/potrdilo-o-usposobljenosti-za-upravljanje-s-postajo-vhf-gmdss), [Pravilnik o upravljanju s čolni](https://pisrs.si/pregledPredpisa?id=PRAV2123)).
