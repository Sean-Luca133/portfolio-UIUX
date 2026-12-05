# AGENTS.md · Portfolio

## Project
Een portfolio website voor een student Toegepaste Informatica die niet te cliché over komt en een eigen stijl heeft. 
Structuur en inhoud: zie content.md


# Gebruikte stack
- Laravel
- Livewire
- Tailwind (dus gebruik classes voor styling en geen losse css files)
- 
- Extra dingen die jij toevoegt, maar vraag alteid eerst of je dit wil gebruiken. Je kan meerdere dingen telijk vragen. 

## Stijl
- Hoofinden: Waffle Soft
- Paragraven: Garet
- Kleuren: zie tailwind style (sandy-brown,light-green,lime-cream, dusty-olive,granite) en hun varianten -> dark theme mag gemaakt worden maar laat het goed er uit zien en voldoen an de principes. (zie UI principes)

## Basis code principes
- Vermeldt altijd je datatypes bij een variable
- Geeg variable duidelijke namen (dus geen enkele letters of cijfers)
- Schrijf altijd doc strings bij hoofdmethods
- bij helper methods vermeldt in commentaar waar ze gebruikt worden (als het veel zijn vermeldt dan de functie in de plaats)
- Bij strings die niet veranderen gebruik enums
- Voor te testen can je altijd een debug sectie maken maar deze moet in commentaar zijn en goed aan geduidt.
- Voor pagina's (als er interactie nodig is) gebruik enkel models en nooit controllers
- Op het einde maak een .md bestand met alles wat je hebt gedaan inclusief waarom. Dit bevat ook alle extra technologien die je hebt toegevoegt.
- Geef bestand namen duidelijk namen naar wat hun functie is.
- Groepeer bestanden logisch in folders.
- Voor veel gebruikte dingen maak componenten en plaats deze in de componenten folder. Als nodig kunnen deze opgedeelt worden in aparte folders

## UI-principes
- Eén primaire actie per scherm- Wat samenhoort, staat dicht bij elkaar
- Tekst links uitgelijnd op één rand
- Contrast van kleur min. 4,5 : 1 , 3:1 bij grote tekst (>30px), klikzones min. 44 px, pagina moet functioneel zijn bij 200% zoom
- gebruik geen kleur om status weer te geven
- knoppen moeten duidelijk zijn wat ze doen via hun tekst alleen all
- Tekst velden moeten altijd labels hebben.
- Afbeeldingen hebben altijd alt tekst.
- Overall waar een arialabel kan is er een vermeldt.
- Navigatie veranderd nooit van layout of vorm enkel kleur voor locatie aan te duiden.
- Laat alteid genoeg wit ruimte maar meest opvallende neemt meeste plaats in. opvallend heid kan zo: grootte,gewicht,kleur/contrast,positie (rechts>links) witruimte. (misbruik gewicht en kleur niet)
- Maak gebruik van van een spacing systeem (per 8px maar kan 4 voor kleine spacing verschillen)
- Gebruik serif fonts voor titles en sans-serif fonts voor andere tekst (zie gebruikte stijl)
- Gebruik een typescale voor de tekst grootes (dus per andere nodige tekst grote gebruik een 1.2 groter font of anderesom)
- Lijn altijd zo veel mogelijk links uit behalve voor een goede reden.
- Kleuren mogen enkel van tailwind komen en nooit aparte hexcodes
- gebruik enkel de kleuren in styles.cs als primaire,secundair en accent en variaties van wit, zwart en grijs als neutrale kleur.
- Maak gebruik van de 60-30-10 regel voor kleur verdeling => 60% neutraal, 30% primaire, 10% accent

## Huidige UI
- Gebruik de stijl die nu aanwezig is het portfolio en pas aan wat nodig is.
NU:
- Sterker border van border-2
- Sterke schaduwen van shadow-[5px_5px_0_#111] (als je wil kan je deze herbruikbaar maken)
- Sterke contrast borden en inhoud
- Veel interactie via hover effects bv. zie profiel icon in header


## Wat te behouden.
- Behoud nav layout waar het een beedje uitsteekt
- Behoud de logo animatie met de skills die voorbij scrollen en het hart dat in twee splitst -> Ook de skills zijn gekleured op basis van soort skill dus bewaar dit.
- How menu achtige layout van de projecten inclusief de spin animatie -> Zoals een game selectie scherm. 
- Behoud het slide van de kaarten -> Behalve als je een beter idee hebt
- Verwijder niet de huidige hover effects -> links, pill boxe, profiel op welcom pagina,...
- Je kan altijd de styling aanpassen maar het veranderen enkel als je het vraagt.

## UX-principes
- Maak gebruik van Nielsen’s 10 Heuristieken (zie volgende punten, bij onduidelijkheid zoek op)
- De gebruiker moet altijd weten in welke staat ze zitten bv. weten op welke pagina
- Elke actie en icoon moet overeenkomen met de echte wereld bv. een cv icoon voor het cv.
- Gebruikers moeten altijd acties ongedaan maken (Dit gaat minder toepasselijk zijn maar let hier voor op)
- Volg standaarde die all gezet zijn door andere websites bv. navigatie boven aan. Maar wijk er af als dit nodig is
- Voorkom fouten die gebruiks kunnen doen via bv. error messages (opnieuw minder toepasselijk maar let hier op)
- Herriner gegevens van gebruikers in plaats hun het laten te onthouden (Opnieuw minder toepasselijk)
- De site moet flexibel zijn voor mensen met minder kennis van het internet maar effecient voor meer gevorderde.
- Hoe het design minimalistisch als in geen druk design maar kan nog steeds uniek gemaakt worden.
- Help met fouten te herkenen via bv. fout meldingen Opnieuw minder toepasselijk)
- Bij onduidelijke stappen geef hulp (Weer minder toepasselijk dus geef niet bij elke stap aan wat te doen enkel voor heel complexe dingen maar tooltips bij hover over knoppen kan wel altijd en zou best gedaan worden.)


## Anti-slop
- Geen verlopen of M-dashes, ook niet in tekst
- Gebruik nooit gebruik van emojies
- Gebruik geen groote headings en deze zouden ook niet één element aangeduid moeten hebben
- Maak geen overgebruik van pill structuren vooral niet in de heading 
- Voeg geen substiltels toe als ze niets toevoegen en liefst zelfs geen 
- Gebruik niet typische codeer clichés zoals codeer vensters of nep terminals
- Overgebruik geen rounding en liefst zelfs geen als het dan er nog goed uit ziet.
- Over gebrijk niet 3-4 kaarten structuren.
- Haal nooit de navigatie balk weg kan enkel vervangen worden door bv. hamburger menu 
- Maak geen gebruik van gradients op geen enkel element.
- Geen tijdlijnen
- Geen avatar inserts
- Maak nooit maar ook echt nooit eigen afbeelding
- Elke pagina is mobile first ontworpen
- Ook voeg zelf nooit tekst toe en gebruik de tekst die er all is. Als je een extra sectie wil toevoegen of ergens echt tekst nodig hebt gebruik lorem ipsum om de ruimte te vullen.
- gebruik cursor pointer voor interactive dingen zoals knoppen of links
- Maak altijd suggesties voor meer interactiviteit/ideën hierover
- Maak de kleuren op dark mode niet te vel maar wel leesbaar. Maar gebruik nog steeds de gevraagde kleuren.
- Maak geen features aan zonder te vragen dat deze goed zijn. Ook vraag het een negeer een optie niet omdat je niet zeker bent. 



## Opdracht
- Verbeter deze portfolio maar hou zijn originele spirit in tact
- Als je ideen hebt vraag ze eerst of ze interesant zijn (dit kan gecombineerd worden met de vragen rond extra technologien)
- Het moet unieker zijn dat het nu is. 