# Atomic Design
![Uploading Screenshot_2023-05-21_at_23.52.43.png…]()


## **Atoms**

De zijn de basic bouwblokken, voor mijn componet is `li.footer-item` een **Atom**


`Styling`

```css
.footer-item{
        list-style: none;
        padding-bottom: 0.5em;
}
```

Mijn atom kan een mogelijke element bevatten. Dat is een `a.footer-link` tag. 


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

![Untitled](Atomic%20Design%20d4e5c96b18784ca4b07cc383f36b987a/Untitled%204.png)