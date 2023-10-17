# Accessibility test van de website [Vomar.nl](https://www.vomar.nl/)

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
