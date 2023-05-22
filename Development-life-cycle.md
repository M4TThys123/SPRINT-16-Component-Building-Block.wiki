# 👀 Analyseren:

Ik ben begonnen met het analyseren van de opdrachten van Component-Library & Component-Building-Block  (`INSTRUCTIONS.md`).

Daarnaast heb ik gekeken naar de gedragscriterium voor deze sprint.

<aside>
💡 `**Probleemoplossend vermogen**`: Je selecteert de juiste principes, conventies en best-practices op het gebied van frontend, interface design en vormgeving om een passende oplossing voor een opdrachtgever te realiseren.

</aside>

## To do:

- [x]  Maak een lijst met principes, conventies best-practices voor het maken van een component library.
- [ ]  Verdeel de lijst in op het gebied van frontend, interface design en vormgeving.
- [x]  Ontwerp een component (*atomic design*)
- [x]  Bouw een component
- [x]  Gebruik *atomic design* ontwerpstrategie
- [ ]  Maak een *morphological chart*
- [x]  Geef child-elements mee
- [ ]  Test het component, eventueel geautomatiseerd maar in ieder geval ook met eindgebruikers en documenteer je inzichten.

## `Best-practices`, `conventie` & `principes` voor het maken van een component library.

### Frontend Development

- `Responsive Web Design`:
- `Semantisch HTML`:
- `Git Workflow`:

### Interface Design

- `Toegankelijkheid`:
- `Herbruikbaarheid`:
- `Documentatie`: documentatie van component, handig voor het gebruik van de component libray

### Vormgeging

- `Consistentie`: kleurgebruik, typografie & icons.
- `Kleurgebruik`: het kleurgebruik moet overkomen met de huisstijl en andere components

# 🎨 Ontwerpen:
## Atomic Design
![](https://github.com/M4TThys123/SPRINT-16-Component-Building-Block/blob/main/assets/Atomic%20Design.png?raw=true)

### **Atoms**
![](https://github.com/M4TThys123/SPRINT-16-Component-Building-Block/blob/main/assets/Atoms.png) <br>
De zijn de basic bouwblokken, voor mijn componet is `li.footer-item` een **Atom**


`Styling`

```css
.footer-item{
        list-style: none;
        padding-bottom: 0.5em;
}
```
#### Sub atoms
![](https://github.com/M4TThys123/SPRINT-16-Component-Building-Block/blob/main/assets/Sub%20Elementen%20Atoms.png) <br>
Mijn atom kan een mogelijke sub atoms bevatten. Dat is een `a.footer-link` tag. 


`Styling`

```css
.footer-item__header{
        color: #2f3135;
        font-size: 1.2rem;
        font-weight: 700;
        transition: .1s ease-in-out;
        padding-top: 1.5em;
        padding-bottom: 0.75em;
        background: linear-gradient(to right,rgba(255,240,33),rgba(255,240,33)),linear-gradient(to right,rgba(0,0,0,.5),rgba(0,0,0,.5),rgba(0,0,0,.5));
        background-size: 100% 3px,0 3px;
        background-position: 100% 100%,0 100%;
        background-repeat: no-repeat;
        transition: background-size .4s;
 }
```

### M****olecule****
![](https://github.com/M4TThys123/SPRINT-16-Component-Building-Block/blob/main/assets/Molecule.png)

Nu gaan we Atomen bij elkaar voegen om een M****olecule te maken. Groepen van**** Atomen samengevoegd. Deze groepen zijn list items

`Styling`

```css
.footer-list{
        display: flex;
        flex-direction: column;
        padding-bottom: 2.5em;
}
```

### Organisms
![](https://github.com/M4TThys123/SPRINT-16-Component-Building-Block/blob/main/assets/Organisms.png)


`Styling`

```css
.footer-list__section{
        background-color: #fff;

        display: flex;
        flex-direction: row;
        gap: 1rem;
        margin: 0 2.5em;

}
```

### ****Templates****
![](https://github.com/M4TThys123/SPRINT-16-Component-Building-Block/blob/main/assets/Templates.png)
## *Morphological chart*

## Adobe XD

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/4c795b43-a53a-4b17-970d-7afc44a447fc/Untitled.png)

### Frontend Development

- `Responsive Web Design`:

# 🔨 Bouwen:

### Iteratie 1

Aller eerst heb ik een voorbeeld versie gebouwd (`<FooterListExample>`).

Dit is een hulpmiddel voor mij omdat ik op deze manier heb besloten hoe ik de data ga opslaan en hoe ik de html in de browser wil hebben. In het vervolg is het handig om deze stap misschien over te slaan. Maar voor deze oefening heeft het mij geholpen.

```html
<section class="footer-list__section">
        <ul class="footer-list">
            <li class="footer-item__header">
                <a href="/beoogdeleerresultaten">1.0 Beoogde leerresultaten</a>
            </li>
            <li class="footer-item">1.01 Humanity-centered digital designers</li>
            <li class="footer-item">1.02 Competenties</li>
            <li class="footer-item">1.03 Werkveld en maatschappij</li>
            <li class="footer-item">1.04 Ontwikkelingen</li>
            <li class="footer-item">1.05 Ambities en dilemma’s</li>
        </ul>
        <ul>
            <li class="footer-item__header">
                <a href="/onderwijsleeromgeving">2.0 Onderwijsleeromgeving</a>
            </li>
            <li class="footer-item">2.01 Onderwijsvisie en didactiek</li>
            <li class="footer-item">2.02 Curriculumopbouw</li>
            <li class="footer-item">2.03 Borging onderwijskwaliteit</li>
            <li class="footer-item">2.04 Onderwijs en praktijk</li>
            <li class="footer-item">2.05 Onderwijs en onderzoek</li>
            <li class="footer-item">2.06 Internationalisering</li>
            <li class="footer-item">2.07 Studenten begeleiding</li>
            <li class="footer-item">2.08 Digitale en analoge voorzieningen</li>
            <li class="footer-item">2.09 Ambities en dilemma's</li></ul>
        <ul>
            <li class="footer-item__header">
                <a href="/toetsing">3.0 Toetsing</a>
            </li>
            <li class="footer-item">3.01 Toetsbeleid en -plan</li>
            <li class="footer-item">3.02 Toetsprogramma en -praktijk</li>
            <li class="footer-item">3.03 Toetsing en feedback</li>
            <li class="footer-item">3.04 Borging en kwaliteit</li>
            <li class="footer-item">3.05 Ambities en dilemma's</li></ul>
        <ul>
            <li class="footer-item__header">
                <a href="/gerealiseerde-leerresultaten">4.0 Gerealiseerde leerresultaten</a>
            </li>
            <li class="footer-item">4.01 Afstudeerproces</li>
            <li class="footer-item">4.02 Borging afstudeerniveau vanuit examencommissie</li>
            <li class="footer-item">4.03 Ambities en dilemma's</li>
        </ul>
</section>
```

### Iteratie 2

Vervolgens heb voor mijzelf na gedacht hoe ik de data het beste kan oplaan. Ik ga dat doen door middel van een `let`

```jsx
let footerList = [
        {
            title: '1.0 Beoogde leerresultaten',
            href: '/beoogdeleerresultaten',
            items: [
                { text: '1.01 Humanity-centered digital designers' },
                { text: '1.02 Competenties' },
                { text: '1.03 Werkveld en maatschappij' },
                { text: '1.04 Ontwikkelingen' },
                { text: '1.05 Ambities en dilemma’s' },
            ],
        },
        {title: '2.0 Onderwijsleeromgeving'...},
        {title: '3.0 Toetsing'...},
        {title: '4.0 Gerealiseerde leerresultaten'...},
]
```

Daarnaast heb ik nagedacht over waar welk stukje data komt uit de footerList arry.

```jsx
<section class="footer-list__section">
        <ul class="footer-list">
            <li class="footer-item__header">
                <a href="{ href }">{ title }</a>
            </li>
            <li class="footer-item">{ text }</li>
        </ul>
</section>
```

Deze code werkt niet! Maar heeft mij geholpen bij de volende iteratie

### Iteratie 3

Bij deze versie heb ik 2 for each loops gemaakt die de data uit mijn footerList arry halen.

```jsx
<section class="footer-list__section">
    {#each footerList as {title, href, items}}
        <ul class="footer-list">
            <li class="footer-item__header">
                <a href={href}>{title}</a>
            </li>
            {#each items as {text}}
                <li class="footer-item">{text}</li>
            {/each}
        </ul>
    {/each}
</section>
```

![Screenshot 2023-05-21 at 03.19.04.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/92e1beab-be1b-4a52-9672-e5cac87a472e/Screenshot_2023-05-21_at_03.19.04.png)

De loop werkt werkt!

### Iteratie 4

![Screenshot 2023-05-21 at 03.19.38.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/1567ff60-f1b6-4020-8ad6-abcfb95ac263/Screenshot_2023-05-21_at_03.19.38.png)

Bij deze iteratie heb ik styling toegevoegd.

```css
.footer-list__section{
        background-color: #fff;

        display: flex;
        flex-direction: row;
        gap: 1rem;
        margin: 0 2.5em;
    }
    .footer-list{
        display: flex;
        flex-direction: column;
        padding-bottom: 2.5em;
    }
    .footer-item__header{
        color: #2f3135;
        font-size: 1.2rem;
        font-weight: 700;
        transition: .1s ease-in-out;
        padding-top: 1.5em;
        padding-bottom: 0.5em;
        background: linear-gradient(to right,rgba(255,240,33),rgba(255,240,33)),linear-gradient(to right,rgba(0,0,0,.5),rgba(0,0,0,.5),rgba(0,0,0,.5));
        background-size: 100% 3px,0 3px;
        background-position: 100% 100%,0 100%;
        background-repeat: no-repeat;
        transition: background-size .4s;
    }
    .footer-item__header  a{
        color: #000000;
    }
```

# ⚙️ Integreren:

Verwerken van feedback

Commits

Pull request 

# ✨Test fase: