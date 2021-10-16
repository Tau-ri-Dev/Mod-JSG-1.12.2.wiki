> Vítejte na oficiální wikipedii neoficiální verze módu AUNIS!
***
# Co je Aunis?
- Aunis je minecraft mod na **verzi 1.12.2**, inspirován seriálem Hvězdná Brána. Přidává do minecraftu transportní zařízení jako Hvězdné brány a transportní kruhy. 
- A název? Aunis je vlastně zkratka z "All you(u) need is stargate" → "Vše co potřebuješ je hvězdná brána"

***
***
# Hvězdná brána
- Hvězdná brána je zařízení, které vytváří umělou červí díru mezi dvěma branami. Po vstupu do brány jste přemístěn (teleportován) na pozici druhé brány.
- Cestování funguje pouze jednosměrně, protože červí dírou nedokáže procházet nic, kromě radiového/elektromagnetického/gravitačního pole, oběma směry.
- Pro více info **[ZDE](https://cs.wikipedia.org/wiki/Hv%C4%9Bzdn%C3%A1_br%C3%A1na_(za%C5%99%C3%ADzen%C3%AD))**

***
## Konstrukce brány
- Po položení base blocku se Vám zobrazí "hologram" struktury brany (umístění blocků) 
- Pokud budete klikat jednotlivými bloky brány (member blocky) na base block, brána se Vám postaví sama (pokud máte dostatek těch to member blocků)

***
## Typy bran
- Mod obsahuje 4 typy bran:
### Orlin´s
- Malá brána o průměru dvou blocků
- **Bránou lze cestovat pouze do Netheru**
- Nabíjí se pomocí přivedeného kabelu, kterým protékají RF jednotky
- **Aktivuje se redstone signálem (např. páčkou)**
- Adresa této brány je statická, to znamená, že se nemění → adresa je adresa Země ze seriálu![Tvůj prohlížeč nepodporuje tento typ obrázku :(](https://rdanderson.com/stargate/glyphs/addresses/earth.png)
- **Brána má maximálně dvě použití!!! (tam a zpět)**
### Universe
- Brána většího průměru
- Dosah brány je velmi malý (lze nastavit v aunis.cfg (dále jen configu))
- Vytáčet lze pouze s počítačem z modu Open Computers (viz. **[Integrace](https://github.com/MineDragonCZ/Aunis1/wiki/CZ-CS#integrace-podporovan%C3%A9-mody))**, anebo **[Universe Dialerem](https://github.com/MineDragonCZ/Aunis1/wiki/CZ-CS#universe-dialer)**
- Nelze vložit **[Capacitor](https://github.com/MineDragonCZ/Aunis1/wiki/CZ-CS#capacitor)** (lze upravit v configu) ani **[Iris upgrade](https://github.com/MineDragonCZ/Aunis1/wiki/CZ-CS#iris-upgrade)**
### MilkyWay
- Velikost brány lze nastavit v configu
- **Dosah mnohem větší (neomezený)**
- Zadávat adresu lze pomocí **[MilkyWay DHD](https://https://github.com/MrJake222/AUNIS/wiki/#milkyway-dhd)** anebo počítače
- Lze vložit až 3 **[Capacitory](https://github.com/MineDragonCZ/Aunis1/wiki/CZ-CS#capacitor)** a lze vložit **[Iris upgrade](https://github.com/MineDragonCZ/Aunis1/wiki/CZ-CS#iris-upgrade)**
### Pegasus
- Velikost brány lze nastavit v configu
- **Dosah též neomezený**
- Zadávat adresu lze pomocí **[Pegasus DHD](https://https://github.com/MrJake222/AUNIS/wiki/#pegasus-dhd)** anebo počítače
- Lze vložit až 3 **[Capacitory](https://github.com/MineDragonCZ/Aunis1/wiki/CZ-CS#capacitor)** a lze vložit **[Iris upgrade](https://github.com/MineDragonCZ/Aunis1/wiki/CZ-CS#iris-upgrade)**
- Zadávání přes počítač je rychlejší, než u MilkyWay brány
***
***
# Transportní kruhy
- Transport Rings (ang.) (dále jen TR)
- Něco jako "výtah"
- Přenáší objekty (entity) po vertikální ose -> mají dosah 255 na výško, ale +-25 na šířku
- **Rychlý transport**
- Adresa se skládá z jednoho "symbolu"
- **Lze cestovat obousměrně**
***
## Konstrukce kruhů
- Položíme TR block (nejlépe jeden block pod zem) s klikneme na něj pravým tlačítkem myši
- Nastavíme adresu a název (adresa musí být mezi 1-6 a název libovolný)
- Uložíme
- Položíme TR controller na zeď blízko TR blocku a zvolíme adresu
- Adresa na TR controlleru se počítá zleva doprava z vrchu dolů
***
***
# Craftingy
- Osobně si myslím, že většina lidí je natolik vyspělá, že používá **[JEI (Just Enough Items)](https://www.curseforge.com/minecraft/mc-mods/jei)**
***
***
# Upgrady
***
## Iris upgrade
- Iris upgrade je item, který je možno vložit do brány (kliknutím na ni)
- Můžete se takto jednoduše zabezpečit svou základnu
### Titanium
- Durabilita je 750 nárazů
### Trinium
- Durabilita je 1000 nárazů
### Shield
- Štít jako na atlantidě
- Bere si 500rf/tick po aktivaci
- Bez durability
***
## Glyphs upgrade
- Každý ze 4 glyph upgradů ti přidá možnost zobrazení určitého počtu symbolů adresy a určitý typ adresy
### Universe glyph upgrade
- Přidá možnost zobrazení (načtení) symbolů brány v podobě universe adresy
### MilkyWay glyph upgrade
- Přidá možnost zobrazení (načtení) symbolů brány v podobě milkyway adresy
### Pegasus glyph upgrade
- Přidá možnost zobrazení (načtení) symbolů brány v podobě pegasus adresy
### Stargate glyph crystal
- Přidá zobrazení úplné adresy brány (všech 9 symbolů) pro každý typ adresy
### DHD glyph crystal
- Přidá možnost zadat všech 9 symbolů na DHD
***
***
# Stargate GUI
***
## Iris mody
### Permanentně zavřeno
- Iris je permanentně zavřená, nelze ji otevřít
### Permanentně otevřeno
- Iris je permanentně otevřená, nelze ji zavřít
### Automatický mód
- Iris se zavře při aktivaci brány z venčí
- Iris nelze ovládat pomocí počítače, lze ji však ovládat pomocí GDO
- Iris lze otevřít "vyťukáním" správného kódu na GDO z druhé strany otevřené červí díry
### OC (open computers) mód
- Iris je plně pod kontrolou počítače
- Kód odeslaný pomocí GDO se vyšle do počítače místo do brány
***
***
# Integrace (Podporované mody)
- Open Computers
- Thermal Expansions (Doporučeno)
- Immersive Engineering
***

> Toto je originál wikipedia, všechny ostatní stránky (EN/US, RU/RUS atd..) jsou kopie a byly přeloženy lidmi z Aunis skupiny, proto je možné, že některé informace na ostatních stránkách nemusí být zcela pravdivé/nejnovější. Děkujeme za pochopení.