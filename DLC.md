# Analyseren
## Userstory
Ik heb gekozen voor de userstory ["Als buurtbewoner wil ik kunnen zien welke stekjes momenteel in de stekjeskast zitten, zodat ik kan overwegen een stekje om te ruilen"](https://github.com/orgs/fdnd-agency/projects/3/views/1?pane=issue&itemId=10803231)

## Data rendering
Ik ben eerst begonnen door te kijken naar de api voor de buurtcamous oost"

![image](https://github.com/NBadeloe/server-side-rendering-server-side-website/assets/48018083/11b2daba-dc99-4188-bfed-bbb4b3c8a66d)

op basis van deze info kon ik verder met het  indelen van de logica en welke technieken ik hiervoor nodig heb:

-homepage(ejs bestand om de gerenderde data te tonen, express voor de route verwerking, de REST Api om de data uit te halen)

-javascript bestand om data op te halen(het maken van routes, het aanspreken van de api, info ophalen/opslaan van api en het hosten van een port.)

Ik ben vanuit het json bestand van de api voor mezelf gaan kijken welke gegevens nodig zijn voor een detail kaartje:

```  <article>
     <img>
        <h2>naam</h2>
        <section>
            <p>
              giftig
              verpotten
              voeding
            </p>
        </section>
     </article>
```

# Ontwerpen
Voor het ontwerp heb ik eigenlijk 1 main component en de basis waar in dit komt. Ik heb mij meer gefocust op het design van de plant detail kaartje.
![image](https://github.com/NBadeloe/server-side-rendering-server-side-website/assets/48018083/139d0fea-ee98-4aee-8299-af54eb5481c7)

Verder heb ik de kleuren van de plantswap huisstijl meegenomen:

![image](https://github.com/NBadeloe/server-side-rendering-server-side-website/assets/48018083/76d12203-f560-4fcc-a942-645a2996656f)


# Bouwen
## REST Api
De leertaak was om de data te kunnnen renderen uit een api. Dit heb ik gedaan door gebruik te maken van de onderstaande technologieën:
* Node.js(helpt met het runnen van een website aan de server kant)
* express(package waarmee het maken van routes naar pages makkelijker gaat)
* ejs (template voor html)

Mijn userstory was "Als buurtbewoner wil ik kunnen zien welke stekjes momenteel in de stekjeskast zitten, zodat ik kan overwegen een stekje om te ruilen". Ik heb ik op de volgende manier in code verwerkt:

[-Index.js (hierin stel ik de basis routes en de connectie met de API)](https://github.com/NBadeloe/server-side-rendering-server-side-website/blob/main/index.js)

[- index.ejs(Hier in heb ik de data van de api gerenderd in een loop. Dus elk plantje word per plant gerenderd in de index.ejs)](https://github.com/NBadeloe/server-side-rendering-server-side-website/blob/main/views/index.ejs)
![image](https://github.com/NBadeloe/server-side-rendering-server-side-website/assets/48018083/68b26c19-c609-457b-901f-1028e88751d6)
```ejs
<article class="card">
            <% if (stekje.fotos[0]) { %>
                <img src="<%=stekje.fotos[0].original %>" width="<%=stekje.fotos[0].width%>"
                height="<%= stekje.fotos[0].heigth %>" alt="stekje <%= stekje.naam %>">
            <% }else{ %>
                <!-- anders een placeholder -->
                <img src="assets/plantIcon.png">
            <% } %>
            
        <section class="card-detail">
            <p>
                <h2><%= stekje.naam %></h2>
                <!-- Niet giftig<br>
                na 3 weken verpotten<br>
                in de lente 1 keer voeden<br> -->
                <%= stekje.giftig %> <br>
                <%= stekje.verpotten %><br>
                <%= stekje.voeding %><br>
            </p>
        </section>               
        </article>
```

# Intergreren
Het live zetten ging in het begin moeilijk maar is uiteindelijk gelukt. Ik heb 2 hosting websites gebruikt hiervoor

## Vercel
Om je project live te zetten op vercel moet je project in een api map zijn, dit omdat vercel alleen de bestanden pakt in de api folder. na dit uitgeprobeerd te hebben lukde het mij nogsteeds niet om het te deployen. daarnaast heb ik ook de node versie geupdrade naar v16 wat ook voor conflicten zorgde ivm de engine die toegvoeg moest worden in de package.json zodat vercel weet op wat voor versie jouw app draait. ik heel veel geprobeerd net als node/packages updaten en gespeeld met de structuur van de mappen(ivm de api folder voor vercel) waardoor alles rommelig is geworden.
![image](https://github.com/NBadeloe/server-side-rendering-server-side-website/assets/48018083/de35b1da-5e9e-4678-b6bf-a7520e8671a3)

### fix voor vercel
Ik heb samen met een docent gekeken en er waren een aantal punten waardoor mijn code lokaal ook niet meer werkt:

-node versie is v16 maar de engine wilt tussen de 14 en 15
-[type module wordt niet meer support in node v16. dit moet uit de package.json gehaald worden](https://weekendprojects.dev/posts/fixing-syntaxerror-unexpected-token-export/)
-import wordt niet gesupport
-[node fetch was v3 maar moet v2 zijn ](https://stackoverflow.com/questions/70820079/error-err-require-esm-require-of-es-module-not-supported)
-[bij node v16 moet je de path ophalen uit een npm package](https://flaviocopes.com/fix-dirname-not-defined-es-module-scope/)

## cyclic
Omdat cyclic voornamelijk gemaakt is voor javascript gebaseerde applicaties. Daarom ging het deployen in een keer goed.Een nadeel van cyclic is dat je maar 1 project gratis kan hosten


# Testen
## Lighthouse test
![image](https://github.com/NBadeloe/server-side-rendering-server-side-website/assets/48018083/571812c1-9bc6-4637-b09f-5e4a74e697e9)

qua design heb ik bevonden dat de text buiten de kaartjes valt.
