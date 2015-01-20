All responses are in JSON format.

## Anime

**List All Anime**

    GET http://api.animeultima.io/anime/list 

Returns a JSON response of all the anime in the database.  
    **id:** ID of the Anime  
    **title:** Anime title.  
    **description:** Description of the anime.  
    **status:** Status of the anime if its **On-Going** or a **Completed** season.  
    **slug:** URL friendly representation of the title.  
    **timestamp:** UNIX timestamp when the anime was added to AnimeUltima.



***


**List All Anime (on-going/completed)**

    GET http://api.animeultima.io/anime/list/(on-going|competed).  
Same response as above.  

***

**Get a detailed info about an anime**

    GET http://api.animeultima.io/anime/view/ANIME_ID  
Same response as above.  

***