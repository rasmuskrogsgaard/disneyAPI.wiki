# kode dokumentation

 ## globale variabler

     myPage: number: current side for vis alle funktioner
## CSS id classes
    showAllButton

## setUpShowAllButton
    find vis alle knappen i DOM med id=showAllButton
    reset myPage til 1 
    addEventListener skal kalde fetchCharacterPage()
## fetchCharacterPage()
    kald loadingscreen()
    fetch fra api baseret på myPage URI https://api.disneyapi.dev/characters?page= myPage husk at bygge som template string
    hvis vi har data så kald showCharacterPage(data) med det data vi har fået.
    kald setupNavButton()    
    hvis vi IKKE har data så vis bruger at der gik noget galt kald showError("fejl 40")
