# Maandag 11 november
Tijdens deze les is er besproken wat de eisen zijn voor het technisch onderzoek. 
Het onderzoek moet een onderzoeksvraag bevatten, hypothese en een conclusie. 

Ik ben in deze les een stappenplan gaan maken over hoe ik mijn onderzoek ga uitvoeren. In de eerste 3 weken heb ik veel geleerd over API linken, werken met filters, svelte, D3, data joins, scales, werken met axes & ticks.

Het stappenplan:
1) API gevonden, API begrijpen, API linken aan svelte (map)
2) D3 chart uitkiezen die het beste past bij mijn onderzoek, deze keuze onderbouwen
3) D3 koppelen met de svelte map, componenten aanmaken
4) Werken met scales, kijken om de D3 component verder uit te werken
5) filter opties toevoegen
6) filter opties werkende maken & koppelen aan de D3
7) Product (volledig met alle filters in de D3 component) uitwerken
8) styling toevoegen aan het gemaakte product tot nu toe
9) onderzoek bijhouden
10) product afmaken, zorgen dat de code clean is en geen foutmeldingen



<details>
  <summary> API linken & werkende maken </summary>

### De API die ik ga gebruiken
De link naar de API : https://data.cdc.gov/NCHS/Indicators-of-Anxiety-or-Depression-Based-on-Repor/8pt5-q6wp/about_data
De API is dynamisch, de dataset is online vanaf 2020 en wordt sinds dat jaar elke time periode geupdate!

Het onderwerp van de API gaat over de mentale gevolgen van Covid-19 in Amerikaanse huishoudens. 
De uitgever is Nationaal Centrum voor Gezondheidsstatistieken 

### API inladen 
Ik ga de API gebruiken, alleen ik loop tegen 1 probleem aan. De API bestaat uit 16.794 rows, maar ik kan maar 1000 rows inladen. 
Door deze keuze moet ik specifieke data gaan inladen die ik wil gebruiken. 

Link : https://support.socrata.com/hc/en-us/articles/202949268-How-to-query-more-than-1000-rows-of-a-dataset > Door gebruik te maken van $limit, kun je een limiet stellen aan de hoeveelheid rows die gaan worden weergegeven. 

***
#### Wat ging er fout bij het inladen van API + de oplossing
De API inladen ging niet volledig foutloos. Als eerst heb ik de opdracht uit week1 Datafetch opnieuw doorgenomen. De code die ik hier had geschreven was javascript. In de les had ik aangenomen dat je componenten aanmaakt in svelte, hierin maakte ik de fout om js in svelte te schrijven zonder de tag <script> te hebben gebruikt. Ook kwam ik er later achter dat als ik data zou willen gebruiken, moet ik "onmount" toepassen. 

Hoe ben ik hierachter gekomen? 
Ik ben dataFetch opnieuw gaan doornemen. Heb ik alles goed doorgelopen? Nee, ik was vergeten de js bestand te linken met de Html. Een heel klein foutje wat een grote impact heeft. Ik heb de Svelte pages verwijderd, heb 2 nieuwe js bestanden aangemaakt, heb deze correct gelinkt en de API werd juist ingeladen ✅
  
</details>


### De API die ik ga gebruiken
De link naar de API : https://data.cdc.gov/NCHS/Indicators-of-Anxiety-or-Depression-Based-on-Repor/8pt5-q6wp/about_data
De API is dynamisch, de dataset is online vanaf 2020 en wordt sinds dat jaar elke time periode geupdate!

Het onderwerp van de API gaat over de mentale gevolgen van Covid-19 in Amerikaanse huishoudens. 
De uitgever is Nationaal Centrum voor Gezondheidsstatistieken 

### API inladen 
Ik ga de API gebruiken, alleen ik loop tegen 1 probleem aan. De API bestaat uit 16.794 rows, maar ik kan maar 1000 rows inladen. 
Door deze keuze moet ik specifieke data gaan inladen die ik wil gebruiken. 

Link : https://support.socrata.com/hc/en-us/articles/202949268-How-to-query-more-than-1000-rows-of-a-dataset > Door gebruik te maken van $limit, kun je een limiet stellen aan de hoeveelheid rows die gaan worden weergegeven. 

***
#### Wat ging er fout bij het inladen van API + de oplossing
De API inladen ging niet volledig foutloos. Als eerst heb ik de opdracht uit week1 Datafetch opnieuw doorgenomen. De code die ik hier had geschreven was javascript. In de les had ik aangenomen dat je componenten aanmaakt in svelte, hierin maakte ik de fout om js in svelte te schrijven zonder de tag <script> te hebben gebruikt. Ook kwam ik er later achter dat als ik data zou willen gebruiken, moet ik "onmount" toepassen. 

Hoe ben ik hierachter gekomen? 
Ik ben dataFetch opnieuw gaan doornemen. Heb ik alles goed doorgelopen? Nee, ik was vergeten de js bestand te linken met de Html. Een heel klein foutje wat een grote impact heeft. Ik heb de Svelte pages verwijderd, heb 2 nieuwe js bestanden aangemaakt, heb deze correct gelinkt en de API werd juist ingeladen ✅

***
#### API begrijpen
De API bestaat uit 14 Columns
1) indicator : (als er extra tijd is, onderzoek doen naar welke symptomen hieronder vallen)
- Symptoms of Anxiety Disorder
- Symptoms of Anxiety Disorder or Depressive Disorder
- Symptoms of Depressive Disorder

2) Group : 
- by age
- by education
- by race/hispanic ethnicity 
- by state

