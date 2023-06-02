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



# Bouwen
## REST Api
De leertaak was om de data te kunnnen renderen uit een api. Dit heb ik gedaan door gebruik te maken van de onderstaande technologieën:
* Node.js(helpt met het runnen van een website aan de server kant)
* express(package waarmee het maken van routes naar pages makkelijker gaat)
* ejs (template voor html)

Mijn userstory was om ervoor te zorgen dat de gebruiker t heb ik op de volgende manier in code verwerkt
# Intergreren
Het live zetten heb ik gedaan met cyclic door deze stappen uit te voeren:

# Testen