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

`  <article>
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
`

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

# Intergreren
Het live zetten gaat moeilijk ivm node errors. Om het toch makkelijk te laten zien heb ik er een gif van gemaakt:


# Testen
