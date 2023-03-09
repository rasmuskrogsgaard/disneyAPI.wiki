# kode dokumentation

 ## globale variabler

     myPage: number: current side for vis alle funktioner

## CSS id classes
    id:  showAllButton
    id: myApp
    id setupSearchBar
    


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

## setupNavButtons()
    create DOMelement for begge knapper
    add event listener til elementer, der enten lægger 1 til eller trækker 1 fra myPage og kald fetchCharacterPage()
    kald fetchCharacterPage()
    append knapper til myApp

## showCharacterPage(array)
    kald setupNavButton()   
    kræver array med ataobjekter
    map array vis navn og billede med template string

## setupSearchBar()
    create DOMelement for searchbar
    lav error message
    brug filter endpoint
    vis søge resultat baseret på data


