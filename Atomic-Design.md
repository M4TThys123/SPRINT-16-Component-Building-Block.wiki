# Atomic Design
![](https://github.com/M4TThys123/SPRINT-16-Component-Building-Block/blob/main/assets/Atomic%20Design.png?raw=true)

## **Atoms**
![](https://github.com/M4TThys123/SPRINT-16-Component-Building-Block/blob/main/assets/Atoms.png) <br>
De zijn de basic bouwblokken, voor mijn componet is `li.footer-item` een **Atom**


`Styling`

```css
.footer-item{
        list-style: none;
        padding-bottom: 0.5em;
}
```
### Sub atoms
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

## M****olecule****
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

## Organisms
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

## ****Templates****
![](https://github.com/M4TThys123/SPRINT-16-Component-Building-Block/blob/main/assets/Templates.png)