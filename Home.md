**Garfield**
----
  _The **Garfield** web service provides a unified API to the YouTube Data service. Endpoints /videos, /search, and /channel are supported currently supported._

* **URL**

  /browse

* **Method:**
  
  `GET` 
  
*  **URL Params**

   **Required:**
 
   _NO REQUIRED PARAMETERS_

   **Optional:**

   `maxResult=[integer]`

   `pageToken=[integer]`


* **Success Response:**
  **If returning a cached response:** 
  * **Code:** 304 <br /> 
  
  **Else**
  * **Code:** 200 <br /> 
    **Content:** 
{  
   "kind":"youtube#videoListResponse",
   "etag":"\"m2yskBQFythfE4irbTIeOgYYfBU/icY3wzlbV-OBecfKjwZ4B2AzRRs\"",
   "nextPageToken":"CAUQAA",
   "pageInfo":{  
      "totalResults":200,
      "resultsPerPage":5
   },
   "items":[  
      {  
         "kind":"youtube#video",
         "etag":"\"m2yskBQFythfE4irbTIeOgYYfBU/v0G6WPKmHPr-wPejjKn26B-7iuM\"",
         "id":"ibPYtFQaGLI",
         "snippet":{  
            "publishedAt":"2017-04-17T10:00:04.000Z",
            "channelId":"UCjzEF5kUZypUftfHD1MKuCg",
            "title":"Kate Upton Performs \"...Baby One More Time\" | Lip Sync Battle Preview",
            "description":"Kate Upton is taking Ricky Martin to school with this throwback to the iconic Britney Spears music video for \"...Baby One More Time!\" Lip Sync Battle airs Thursdays at 10/9c on Spike. Subscribe to Lip Sync Battle: http://bit.ly/17wiz6n\n\nTHE OFFICIAL LIP SYNC BATTLE APP\nChoose your song, customize your look, and Battle your friends *New songs and new masks added!*\nDownload now on the App Store: http://apple.co/2e4rSzd\n\nDOWNLOAD THE SPIKE APP TO WATCH FULL EPISODES\niOS: http://apple.co/18VB05f  \nAndroid: http://bit.ly/1QuO2aw  \nor watch on Spike.com: http://spke.co/1pqIENU \n     (Sign in with your TV Provider)\n\n\nFollow Lip Sync Battle!\nFacebook: https://www.facebook.com/spikelipsyncbattle\nTwitter: @SpikeLSB https://twitter.com/SpikeLSB \nInstagram: @SpikeLSB https://instagram.com/SpikeLSB/\nOfficial Playlist on Spotify: http://spoti.fi/1EvIXgh\nGiphy: http://giphy.com/lipsyncbattle\nTumblr: http://lipsyncbattle.tumblr.com/\n\nLip Sync Battle is back for another season of epic performances from the hottest stars on the planet! Each week, A-list celebrities go toe to toe, syncing contemporary hits and classic tracks, all for the ultimate bragging rights: the title of Lip Sync Battle Champion. Hosted by LL Cool J and Chrissy Teigen.",
            "thumbnails":{  
               "default":{  
                  "url":"https://i.ytimg.com/vi/ibPYtFQaGLI/default.jpg",
                  "width":120,
                  "height":90
               },
               "medium":{  
                  "url":"https://i.ytimg.com/vi/ibPYtFQaGLI/mqdefault.jpg",
                  "width":320,
                  "height":180
               },
               "high":{  
                  "url":"https://i.ytimg.com/vi/ibPYtFQaGLI/hqdefault.jpg",
                  "width":480,
                  "height":360
               },
               "standard":{  
                  "url":"https://i.ytimg.com/vi/ibPYtFQaGLI/sddefault.jpg",
                  "width":640,
                  "height":480
               },
               "maxres":{  
                  "url":"https://i.ytimg.com/vi/ibPYtFQaGLI/maxresdefault.jpg",
                  "width":1280,
                  "height":720
               }
            },
            "channelTitle":"Lip Sync Battle on Spike",
            "tags":[  
               "Singing",
               "Lip Sync Battle",
               "Dancing",
               "Lip Syncing",
               "Spike",
               "Jimmy Fallon Lip Sync Battle",
               "LL Cool J",
               "Chrissy Teigen",
               "Music",
               "Comedy",
               "lip sync",
               "battle",
               "dance",
               "Lip Sync Show",
               "lsb",
               "kate upton",
               "britney spears",
               "baby one more time",
               "hit me baby one more time",
               "kate",
               "upton",
               "britney",
               "spears",
               "ricky martin",
               "hit me baby one more time music video",
               "britney spears lip sync",
               "kate upton lip sync"
            ],
            "categoryId":"24",
            "liveBroadcastContent":"none",
            "localized":{  
               "title":"Kate Upton Performs \"...Baby One More Time\" | Lip Sync Battle Preview",
               "description":"Kate Upton is taking Ricky Martin to school with this throwback to the iconic Britney Spears music video for \"...Baby One More Time!\" Lip Sync Battle airs Thursdays at 10/9c on Spike. Subscribe to Lip Sync Battle: http://bit.ly/17wiz6n\n\nTHE OFFICIAL LIP SYNC BATTLE APP\nChoose your song, customize your look, and Battle your friends *New songs and new masks added!*\nDownload now on the App Store: http://apple.co/2e4rSzd\n\nDOWNLOAD THE SPIKE APP TO WATCH FULL EPISODES\niOS: http://apple.co/18VB05f  \nAndroid: http://bit.ly/1QuO2aw  \nor watch on Spike.com: http://spke.co/1pqIENU \n     (Sign in with your TV Provider)\n\n\nFollow Lip Sync Battle!\nFacebook: https://www.facebook.com/spikelipsyncbattle\nTwitter: @SpikeLSB https://twitter.com/SpikeLSB \nInstagram: @SpikeLSB https://instagram.com/SpikeLSB/\nOfficial Playlist on Spotify: http://spoti.fi/1EvIXgh\nGiphy: http://giphy.com/lipsyncbattle\nTumblr: http://lipsyncbattle.tumblr.com/\n\nLip Sync Battle is back for another season of epic performances from the hottest stars on the planet! Each week, A-list celebrities go toe to toe, syncing contemporary hits and classic tracks, all for the ultimate bragging rights: the title of Lip Sync Battle Champion. Hosted by LL Cool J and Chrissy Teigen."
            },
            "defaultAudioLanguage":"en"
         },
         "contentDetails":{  
            "duration":"PT34S",
            "dimension":"2d",
            "definition":"hd",
            "caption":"true",
            "licensedContent":true,
            "projection":"rectangular"
         },
         "status":{  
            "uploadStatus":"processed",
            "privacyStatus":"public",
            "license":"youtube",
            "embeddable":true,
            "publicStatsViewable":false
         },
         "statistics":{  
            "viewCount":"2041863",
            "likeCount":"8180",
            "dislikeCount":"3192",
            "favoriteCount":"0",
            "commentCount":"2729"
         },
         "player":{  
            "embedHtml":"\u003ciframe width=\"480\" height=\"270\" src=\"//www.youtube.com/embed/ibPYtFQaGLI\" frameborder=\"0\" allowfullscreen\u003e\u003c/iframe\u003e"
         }
      },
   ]
}
 
* **Error Response:**

  <_Most endpoints will have many ways they can fail. From unauthorized access, to wrongful parameters etc. All of those should be liste d here. It might seem repetitive, but it helps prevent assumptions from being made where they should be._>

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "Log in" }`

  OR

  * **Code:** 422 UNPROCESSABLE ENTRY <br />
    **Content:** `{ error : "Email Invalid" }`

* **Sample Call:**

  <_Just a sample call to your endpoint in a runnable format ($.ajax call or a curl request) - this makes life easier and more predictable._> 

* **Notes:**

  <_This is where all uncertainties, commentary, discussion etc. can go. I recommend timestamping and identifying oneself when leaving comments here._> 