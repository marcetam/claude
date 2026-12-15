# Generator koda za IPS plaćanje

**Plugin za Claude:** od računa ili uplatnice napravi NBS IPS QR kod, koji skeniraš u mobilnom bankarstvu i platiš, bez ručnog prepisivanja.

Korisno za račune koji nemaju IPS QR kod: Yettel, komunalije, dobavljači i slično.

| | |
|---|---|
| **Autor** | Miloš Marčeta |
| **Email** | [marcetam@marcetam.net](mailto:marcetam@marcetam.net) |
| **Verzija** | 1.0.0 |
| **Licenca** | MIT |

## Kako radi

1. Pošalješ Claude-u **PDF ili screenshot** računa. Možeš poslati i više računa odjednom.
2. Claude sa računa pročita račun primaoca, primaoca, iznos, model i poziv na broj.
3. Proveri kontrolne brojeve računa i poziva na broj (mod 97), da bi uhvatio pogrešno pročitanu cifru.
4. Napravi PNG sa NBS IPS QR kodom i pored njega ispiše podatke koje je upisao u kod.
5. Skeniraš kod u aplikaciji banke, uporediš podatke sa računom i platiš.

Primer poruke Claude-u:

> Napravi mi IPS QR kod za ovaj račun.

## Instalacija

1. Preuzmi `generator-koda-za-ips-placanje.zip` iz [releases](../releases/generator-koda-za-ips-placanje.zip) ili spakuj ovaj folder u zip. Fajl `.claude-plugin/plugin.json` mora biti na vrhu arhive.
2. U Claude-u otvori **Customize → Plugins → Upload a plugin** i izaberi zip.
3. U podešavanjima uključi izvršavanje koda i pravljenje fajlova (code execution / file creation). Plugin crta QR kod tako što pokrene kratak kod.

Nazivi stavki u podešavanjima mogu se malo razlikovati, zavisno od verzije aplikacije.

## Šta je u QR kodu

Koristi se NBS IPS „PR“ format (nalog za prenos):

```
K:PR|V:01|C:1|R:265104031000049722|N:Yettel d.o.o. Beograd, Omladinskih brigada 90, 11070 Beograd|I:RSD30710,16|SF:221|S:Racun 202610/6.256735|RO:9774287229092610
```

| Polje | Značenje |
|---|---|
| `R` | račun primaoca, 18 cifara |
| `N` | naziv i adresa primaoca |
| `I` | valuta i iznos (decimalni zarez) |
| `SF` | šifra plaćanja |
| `S` | svrha uplate |
| `RO` | model + poziv na broj |

Ako šifra plaćanja nije odštampana na računu, koristi se **221** i Claude će ti to reći.

## ⚠️ Odricanje od odgovornosti

Plugin koristiš **na sopstvenu odgovornost**. Podatke sa računa čita veštačka inteligencija i može da pogreši. Kontrolni brojevi hvataju većinu grešaka, ali ne sve: na primer, ne mogu da otkriju pogrešan iznos.

**Pre nego što potvrdiš plaćanje, uvek uporedi račun primaoca, iznos i poziv na broj u aplikaciji banke sa originalnim računom.**

Autor ne odgovara ni za kakvu štetu, pogrešnu uplatu ni gubitak nastao korišćenjem ovog plugina. Plugin nije povezan sa Narodnom bankom Srbije, bankama ni izdavaocima računa.

## Licenca

[MIT](./LICENSE) © 2026 Miloš Marčeta
