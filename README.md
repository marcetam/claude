# Claude plugini – Miloš Marčeta

Kolekcija pluginova za [Claude](https://claude.ai), napravljenih za svakodnevne poslove u Srbiji.

Svaki plugin je jedan folder. U njemu je manifest (`.claude-plugin/plugin.json`) sa nazivom, autorom i licencom, kao i skill (`SKILL.md`) koji Claude-u objašnjava kako da obavi zadatak. Kad dodaš plugin u Claude, Claude ga sam koristi kad god zatreba.

## Plugini

| Plugin | Opis |
|---|---|
| [**Generator koda za IPS plaćanje**](./generator-koda-za-ips-placanje) | Od PDF-a ili screenshota računa ili uplatnice napravi NBS IPS QR kod, koji skeniraš u mobilnom bankarstvu i platiš. |

Detalji o svakom pluginu su u README-u u njegovom folderu.

## Instalacija

1. Preuzmi zip plugina iz [releases](./releases/generator-koda-za-ips-placanje.zip) ili spakuj folder plugina u zip. Fajl `.claude-plugin/plugin.json` mora biti na vrhu arhive.
2. U Claude-u otvori **Customize → Plugins → Upload a plugin** i izaberi zip.
3. U podešavanjima uključi izvršavanje koda i pravljenje fajlova (code execution / file creation).
4. Počni nov razgovor i napiši šta ti treba, na primer:
   > Napravi mi IPS QR kod za ovaj račun.

Nazivi stavki u podešavanjima mogu se malo razlikovati, zavisno od verzije aplikacije.

## Struktura repoa

```
.
├── README.md
├── LICENSE
├── releases/
│   └── generator-koda-za-ips-placanje.zip
└── generator-koda-za-ips-placanje/
    ├── .claude-plugin/
    │   └── plugin.json
    ├── skills/
    │   └── generator-koda-za-ips-placanje/
    │       └── SKILL.md
    ├── README.md
    └── LICENSE
```

## Doprinos

Novi plugini i ispravke su dobrodošli. Otvori issue ili pošalji pull request.
Svaki plugin treba da ima svoj folder sa:
- `.claude-plugin/plugin.json`, gde su naziv, verzija, autor i licenca,
- `skills/<naziv>/SKILL.md`, sa uputstvom za Claude-a,
- `README.md`, sa opisom za korisnike.

## ⚠️ Odricanje od odgovornosti

Plugine koristiš **na sopstvenu odgovornost**. Rade uz pomoć veštačke inteligencije, koja može da pogreši. Kod plaćanja uvek uporedi podatke u aplikaciji banke sa originalnim računom pre nego što potvrdiš. Autor ne odgovara ni za kakvu štetu nastalu korišćenjem pluginova. Softver se pruža „kakav jeste“ (as is), u skladu sa [MIT licencom](./LICENSE).

## Autor

Miloš Marčeta – [marcetam@marcetam.net](mailto:marcetam@marcetam.net)

## Licenca

[MIT](./LICENSE) © 2026 Miloš Marčeta
