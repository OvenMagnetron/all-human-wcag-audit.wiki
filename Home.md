# Accessibility test van de website [Vomar.nl](https://www.vomar.nl/)
![image](https://github.com/OvenMagnetron/all-human-wcag-audit/assets/91184609/a50ef693-1782-4c66-b18e-8fa956f1f849)

## Lighthouse Audit
![image](https://github.com/OvenMagnetron/all-human-wcag-audit/assets/91184609/eadf811f-f382-4885-9b79-ed503c82de33)

### Problemen
#### **Image elements do not have [alt] attributes**  
Probleem: De image elementen hebben geen alt atribuut, hierdoor is het niet te lezen voor screenreaders.  
Oplossing: Geef de images een alt tekst doormiddel van de alt atribuut.  

#### **[user-scalable="no"] is used in the <meta name="viewport"> element or the [maximum-scale] attribute is less than 5.**  
Probleem: Zoomen is uitgeschakeld op de website, hierdoor kun je niet inzoomen als je iets niet goed kan lezen.   
Oplossing: Zet zoomen aan en maak de site hierop responsive.  

#### **Background and foreground colors do not have a sufficient contrast ratio.**  
Probleem: Het contrast met de achtergrond en voorgrond is niet in een goede ratio, hierdoor kunnen er stukjes tekst niet leesbaar zijn.   
Oplossing: Zorg dat de ratio van het contrast beter is, gebruik iets andere kleuren of kijk voor andere oplossingen.  

### Goede uitkomsten
#### **Buttons have an accessible name**  
Uitleg: Alle knoppen hebben een toegankelijke naam. Dit is beter voor screenreaders.  

#### **[id] attributes on active, focusable elements are unique**  
Uitleg: Elementen hebben een eigen id, dat is netter.

#### **Document has a <title> element**  
Uitleg: De site heeft een title element, dit is de naam van de pagina.

## Handmatige accessibility Review
### Start with the keyboard.
* Outline: none bij het tabben door de site.  
> Als ik door de site tab dan is er geen outline zichtbaar. Hierdoor kunnen mensen niet goed navigeren met een visuele beperking.  
* Overeen komen van het tabben met de volgorde in de bijv. dropdowns.  
> Als de outline zichtbaar is bekijk dan of dit overeenkomt met de dropdowns. Is er een juiste volgorde of niet.  
* Verwijder ontzichtbare elementen.  
> N.V.T.  

### Try it with a screen reader.
* Alt text bij de images.  
>  Er zijn bij enkele images geen alt text. Voeg deze toe!
* Custom controls bij de aria-labels.
> De menu's hebben geen aria-labels eraan toegevoegd.
* De volgorde van de screen reader.
> De volgorde van de site was goed.

### Interactive elements like links and buttons should indicate their purpose and state
* Bij links, buttons en andere ineractive moeten duidelijk zijn.
> Doormiddel van kleur is er duidelijk gemaakt wat links zijn. Knoppen kunnen wel wat duidelijker.
* Over een link of button hoveren moet duidelijk zijn.
> Er gebeurd helaas niks als je op een link of button hovered. Dit kan heel makkelijk worden toegevoegd door een andere kleur aan de link of button te geven.

### Take advantage of headings and landmarks
* H1-h6 hirachie.
> Er wordt goed gebruik gemaakt van de headings. Ze bouwen het netjes af (beginnen met h1, dan h2 etc.).
* Gebruik landmarks en roles.
> Er wordt helaas geen gebruik gemaakt van roles. Voeg bijvoorbeeld aan de zoek bar een role toe met "search" of iets dergelijks.
* Vermijd de role "application".
> Dit wordt niet gebruikt.

## Conclusie
Er zijn nog genoeg problemen die opgelost kunnen worden op de website. Probeer de site wat toegankelijker te maken.

## Feedback
### Feedback van Tom:
Je zou nog bij de oplossingen stukjes code kunnen toevoegen.  
Eventueel nog wat plaatjes toevoegen om het duidelijker te maken.