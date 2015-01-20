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

## Episodes  

**Get Episode List**  

    GET http://api.animeultima.io/episodes/list/ANIME_ID  

Gets a list of episodes from an anime.  

**id:** Episode ID  
**episode_num:** Episode number  
**status:** Status of the episode. **aired** or **upcoming** episode.  
**timestamp:** UNIX timestamp when the episode has been added to AnimeUltima  
**views:** View count for the episode.  
**airdate:** Date the actual episode was aired on Japanese television.  


**Get the last x episodes added to AU**  

    GET http://api.animeultima.io/episodes/newepisodes/COUNT  

Gets the latest releases on AU. The ones present on the frontpage.  

**anime_id:** ID of the anime.  
**episode_num:** Episode number.  
**  

## Video
  
**Get the video**  

    GET http://api.animeultima.io/ANIME_ID/EPISODE_NUM  

Returns the path to the mp4 file for that episode.