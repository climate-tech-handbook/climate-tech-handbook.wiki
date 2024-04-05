# Get audio links via Spotify API, why?  

Spotify has a wide range of customers and also offers mature podcast features. Many websites integrate their podcast resources with Spotify.  

Additionally, Spotify provides developers with a user-friendly API to help gather URLs of episodes, playlists, and more. You can easily check the official API documentation, which is my favorite way to get information.  

By making web requests, we can obtain the necessary information. 💚🩵💚🩵

# How do we use it??  
1. Get the credentials from Spotify official site.
[Go there 👉](https://developer.spotify.com/documentation/web-api/tutorials/getting-started)
  
![image](https://github.com/climate-tech-handbook/climate-tech-handbook/assets/97133994/209be2bd-f739-4bba-b04c-f8fed4eb3b32)

2. Get the clientID for API request
![image](https://github.com/climate-tech-handbook/climate-tech-handbook/assets/97133994/9af58867-4038-4dc5-9964-88aca4ae743e). 

3. Use Postman/curl/other.. To send HTTP request
https://developer.spotify.com/documentation/web-api/reference/get-a-shows-episodes. 
```
https://api.spotify.com/v1/shows/4C5Qx3wJn0GeTnDxIVYcAR/episodes?limit=5&offset=1
```  
Don't forget to add bearer token! 👍🏻
![image](https://github.com/climate-tech-handbook/climate-tech-handbook/assets/97133994/12ced0ca-f980-4259-8a19-04d535cecd98)

4. We got a lot of information!  
The response from the Spotify API contains several key properties for each podcast episode. Here's a breakdown of what each property represents:
> 1. audio_preview_url: A URL to a short audio clip preview of the episode.
> 2. description: A brief summary or overview of the episode's content.
> 3. duration_ms: The duration of the episode in milliseconds.
> 4. explicit: A boolean flag indicating whether the episode contains explicit content.
> 5. external_urls: Contains URLs to access the episode on external platforms, such as a direct link to the episode on Spotify.
> 6. href: A URL to the API endpoint for this specific episode.
> 7. html_description: A detailed description of the episode in HTML format, often including hyperlinks and formatted text.
> 8. id: A unique identifier for the episode.
> 9. images: An array of images associated with the episode, typically in different sizes (height and width specified).
> 10. is_externally_hosted: Indicates whether the episode is hosted on an external server or on Spotify's servers.
> 11. is_playable: A boolean flag indicating whether the episode can be played.
> 12. language: The primary language of the episode.
> 13. languages: An array of languages used in the episode.
> 14. name: The title of the episode.
> 15. release_date: The date the episode was released.
> 16. release_date_precision: The precision of the release date (e.g., day, month, year).
> 17. type: The type of content, in this case, an "episode".
> 18. uri: A Spotify URI (Uniform Resource Indicator) for the episode, which can be used to play the episode within Spotify applications.  

5. What we need for podcast analysis?
![image](https://github.com/climate-tech-handbook/climate-tech-handbook/assets/97133994/2ab564cc-6e11-4aa5-a7ce-8cb92a982512)
![image](https://github.com/climate-tech-handbook/climate-tech-handbook/assets/97133994/0b3ab0f8-7a4e-4048-94d7-46d2d7dc5886)
![image](https://github.com/climate-tech-handbook/climate-tech-handbook/assets/97133994/5f6e6b17-cf47-41ab-b0fa-2040ac135f9a)

- Name
- Description
- Spotify URL

# See code to get more details 🧡💛🧡💛