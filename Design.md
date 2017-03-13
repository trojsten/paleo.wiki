Paleo bude systém na správu datábazy trojstenových vedúcich. Tento dokument popisuje základnú architektúru systému.

## Hlavná myšlienka

Trojsten používa množstvo služieb, ktoré pracujú s databázou vedúcich (GApps, Web, GitLab, servre ...). Aby sme sa zo synchronizácie nezbláznili chceme mať **práve jeden** zdroj informácií. Tento zdroj nazveme hlavnou databázou.

V hlavnej databáze budú uložené všetky dáta o používateľoch, ktoré máme. Vždy keď sa nejaké dáta zmenia, bude potrebné zmenu propagovať do napojených služieb. Zistovanie, ktoré dáta boli zmenou ovplyvnené a čo všetko treba update-tnuť je náročné a chybové. Dovolíme si ted po každej zmene pregenerovať všetky dáta (až na priamočiare optimalizácie a bezpečnostné výnimky popísané nižšie). Pre každú službu napojenú na Paleo teda napíšeme skript, ktorý dostane kompletnú hlavnú databázu a zabezpečí, aby sa daná služba správne aktualizovala.

Na druhej strane Palea budú ľudia ktorí budú chcieť meniť dáta. Tí sa delia na administrátorov, ktorí vedia čo robia a môžu meniť všetko a používateľov, ktorí občas nevedia čo robia, ale chcú si sami zmeniť základné info či heslo bez otravovania adminov. Bude na to treba spraviť rozhranie.

## Vonkajšie entity

Ľudské chápanie objektov, s ktorými Paleo pracuje.

  - **user** bude vedúci Trojstenu. Každý, ktorého sme kedy mali a každý, ktorého kedy budeme mať. Jedine, že by si explicitne želali byť zmazaní.
  - **team** bude zoskupenie **user**-ov, predstavujúci reálnu skupinu vedúcich dlhodobo pracujúcich na nejakom projekte / akcii. Má zmysel, ak sa využije naprieč rôznymi službami. Dobrý príklad tímu sú jednotlivé semináre, tech tím, rooti, akadémia tím, fundraising tím. Zlé príklady sú admini trojstenwebu (mali by byť zadefinovaní nezávisle od tretej služby), vedúci na sústredku (príliš krátke a malé zoskupenie - stačí im google group).
  - **group** bude predstavovať skupinu vedúcich s podobným záujmom. Budú sa exportovať do vonkajšieho sveta, kde sa na ich základe budú pridelovať dáta. Vnútorne však bude iba zoskupenie niekoľkých **teamov**. Každý **team** je implicitne aj **group**. Okrem toho vieme mať ešte napríklad **group** pre fyzikov, matikov, informatikov, vedúcich SŠ seminárov, vedúcich ZŠ seminárov, všetkých aktívnych vedúcich, ...

## Architekturálne komponenty

Hlavné časti, na ktoré sa bude deliť zdrojový kód Palea.

  - **core [1]** zapúzdruje základnú funkcionalitu Palea: hlavnú databázu, logiku spúšťania updatov
  - **module [n]** zapúzdruje funkcionalitu týkajúcu sa napojenia konkrétnej služby na Paleo: generovanie databázy / súboru, transport dát, notifikácia napojenej služby na zmenu.
  - **admin [1]**  zapúzdruje rozhranie na editáciu databázy pre administrátorov. Má abstrakciu na prístup k jednotlivým **module**s
  - **view [n]** zapúzdruje rozhranie na editáciu vlastného účtu pre bežných používateľov. Má hardcoded interop s konkrétnymi **module**s, ktoré to vyžadujú. Príklad **view** je napríklad profilová stránka a stránka pre zabudnuté heslo.

## Dátové modely

Úplný zoznam modelov s neúplným zoznamom fieldov. Relations podrobne nepopisujem, predpokladám inteligenciu čitateľa.

  - **user**
      - zodpovedá entite
      - obsahuje meno, backup-email (outside trojsten), primary-email, telefón, flag aktívnosti, ...

  - **team**
      - zodpovedá entite
      - má slug (unikátny id string)
      - M2M na **user**s

  - **group**
      - zodpovedá entite
      - má slug (unikátny id string)
      - M2M na **team**s
      - treba zabezpečiť aby každý **team** mal svoju **group**, v ktorej je sám (vzhľadom na malý počet, by to malo stačiť manuálne)

  - **module**
      - zodpovedá komponentu
      - má slug (unikátny id string) pomocou ktorého je prepojený so zdrojovým kódom.

  - **user-metadata** a **group-metadata**
      - môžu existovať pre každú dvojicu <**user** / **group**, **module**>
      - obsahujú JSON validovaný pomocou [JSON Schemy](http://json-schema.org/) špecifikovanej v **module**.

  - **@TODO:** e-maily / aliasy
