# Pexeso 

Autor: Jáchym Kout

## 1. Herní logika

- **Co je na začátku na herní ploše:** Mřížka čtvercových karet otočených rubem nahoru , nad plochou je název hry a počítadlo tahů nastavené na 0.
- **Co hráč dělá:** Kliká postupně na dvě libovolné karty v hrací ploše.
- **Co se stane po jeho akci:** Karty se otočí na textovou lícovou stranu; pokud se texty shodují, karty zůstávají otočené, pokud ne, po krátké prodlevě se otočí zpět.
- **Co se počítá:** Počet tahů (jeden tah = otočení dvojice karet) a počet nalezených dvojic.
- **Kdy hra končí a co se pak zobrazí:** Hra končí po nalezení všech dvojic; zobrazí se celkový počet tahů a tlačítko pro restart hry.
- **Co udělá tlačítko Nová hra:** Vynuluje počítadlo tahů, zamíchá karty do nového pořadí a všechny je otočí zpět rubem nahoru.

## 2. Uživatelské rozhraní

- **Desktop:** Nnemám ještě vymyšlené.
- **Mobil:** Nnemám ještě vymyšlené.

## 3. Assets

Obrázky jsou ve složce [img/](img/). 

## 4. Zdroje

- **Návody, kód:** Bootstrap 5 dokumentace, zdroj 1, zdroj 2
- **AI nástroje:** Gemini (návrh struktury HTML/CSS pro otáčení karet a základní herní logika v JS)