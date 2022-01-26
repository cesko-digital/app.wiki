Poznámky k uložení dat; viz též [starší diskuzi v Jiře](https://cesko-digital.atlassian.net/browse/PD-163).

# Airtable

Aktuálně máme strukturovaná data (projekty, eventy, hledané role, …) uložená v Airtable, odkud se při každém překladu webu stahují.

Výhody:

* Airtable používáme hodně ve zbytku organizace, uživatelé jsou na ni zvyklí.
* Data v Airtable se dají snadno propojovat s jinými Airtable databázemi v organizaci.
* Velmi snadno můžeme přidat automatizace, například zasílání e-mailů.

Nevýhody:

* Nejde o open-source řešení a hrozí nám vendor lock-in.
* Nemáme jasně dořešený tarif; kdybychom měli začít platit, bude to drahé.
* Airtable neumožňuje dostatečně vynutit integritu vkládaných dat (nemá ani povinná pole!), takže musíme být hodně defenzivní při jejich načítání. Když narazíme na chybu při načítání z DB, už je těžké o ní dát vědět tomu, kdo ji způsobil. (Oproti situaci, kdy bychom nějak uměli validovat data už při zadávání.)
* Jelikož přístup k Airtable [nejde snadno zařídit pouze pro čtení](https://support.airtable.com/hc/en-us/articles/360056249614-Creating-a-read-only-API-key), znamená to, že kdokoliv chce hackovat na našem webu, potřebuje buď klíče pro čtení i zápis, anebo musí dostat nějaká „testovací“ data. Ani jedno z toho není pěkné.
* Varianta s Airtable vyžaduje nějaký „magický čudlík“ pro „uložení dat“, přesněji řečeno pro přenasazení webu. Jde to nějak zařídit, ale není to pro editory tak intuitivní jako mít velké tlačítko Save přímo někde v UI.
* Varianta s Airtable nemá jasnou funkci Preview.
* Airtable není moc vhodná pro delší textová data, například blog posty. Má editor rich textu, ale není vhodný na delší texty.

# Headless CMS + data v repu

Nabízí se využít nějaké headless CMS, například [Netlify CMS](https://www.netlifycms.org/), a ukládat data přímo v repu (tedy co změna, to commit). Výhody

* Dokonalá kontrola integrity dat – co změna, to pull request a kompletní test suite, takže lze integritu dat kontrolovat libovolně složitě.
* Preview zdarma – máme klasické workflow s pull requesty.
* Lepší podpora delších textových dat.
* Jasně definovaný bod uložení. Máme tlačítko Save a víme, kdy se co uloží. Nemůže dojít k tomu, že se web přenasadí uprostřed nějaké změny v Airtable.
* Data jsou součástí repa, takže máme jednak mnohem lépe reprodukovatelné buildy (co se sestavilo jednou, sestaví se velmi pravděpodobně i podruhé), jednak nikdo nepotřebuje další API klíče pro běžný vývoj.
* Konkrétně do Netlify CMS jde integrovat i vlastní widgety, takže se nabízí možnost napsat například vlastní upload obrázků a podobně.
* Můžeme v Netlify CMS povolit editaci kýmkoliv (!), takže by nám libovolní kolemjdoucí mohli posílat návrhy na úpravy dat na webu.

Nevýhody:

* Komplikované workflow pro ne-uživatele GitHubu, spíše spartánské editační UI.
* Duplikace dat. Momentálně máme všechno krásně provázané v Airtable a museli bychom patřičné datasety zkopírovat do repa webu.
* Přicházíme o hezkou možnost ad-hoc práce s daty v Airtable, tedy například praktické filtrování, exporty a podobně.
* Jak to bude s merge konflikty? Pokud budeme mít v Portálu hodně dat a editoři je budou měnit najednou, nebude se to někde zasekávat kvůli konfliktům?

# Headless CMS + data v regulérní DB

Třetí možnost je headless CMS à la [Strapi](https://strapi.io), které ukládá data někde „u sebe“ v regulérní databázi přístupné přes API. Výhody a nevýhody TBD.