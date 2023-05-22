a# Atomic Design

![Screenshot 2023-05-21 at 23.52.43.png](Atomic%20Design%20d4e5c96b18784ca4b07cc383f36b987a/Screenshot_2023-05-21_at_23.52.43.png)

## A**toms**

De zijn de basic bouwblokken, voor mijn componet is `li.footer-item` een **Atom**

![Untitled](Atomic%20Design%20d4e5c96b18784ca4b07cc383f36b987a/Untitled.png)

`Styling`

```css
.footer-item{
        list-style: none;
        padding-bottom: 0.5em;
}
```

Mijn atom kan een mogelijke element bevatten. Dat is een `a.footer-link` tag. 

![Untitled](Atomic%20Design%20d4e5c96b18784ca4b07cc383f36b987a/Untitled%201.png)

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

![Untitled](Atomic%20Design%20d4e5c96b18784ca4b07cc383f36b987a/Untitled%202.png)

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

![Untitled](Atomic%20Design%20d4e5c96b18784ca4b07cc383f36b987a/Untitled%203.png)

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