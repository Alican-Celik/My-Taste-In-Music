# What is rym?
    Rate your music (rateyourmusic.com) is an online platform where users rate, log and review releases from different times, places and genres.
    I have been using rym for quite some time and reviewed or logged hundreds of albums each carrying data about the album on the web page.

## What are recorded in an album page?
    release year, mean rating, number of ratings, primary and secondary genres, descriptors and album id are visible in any release page 
    Furthermore the place that the band was founded or the artists were born in can be seen in artist's pages


## How to get the data
    In your user profile page you can get your catalog in which every release you marked as owned or rated along with the release date of the record
    it's ownership status, the artist's name and your rating is given to you as a csv. I have converted it to a json file and added it here. However the site
    does not give you average rating of the release,it's genres or descriptors and only way to get that information is to scrape the site or get those informations
    from other sites like discog. Unfortunately rym is very strict about automated browsing of their site and code required to scrape the site is long and tiresome.

## How to get the full data?
    The problem is that for any kind of EDA or hypothesis testing we need the data that the site holds. Luckily we have some ways in which we can get that data. 
    The way I first approached the problem was that to use artist names to generate url's of their release pages. This did better than expected and gave me almost
    half of the data that I needed, however half of the data is not enough therefore in my second attempt I used album id's to make searches in the site and get
    the url of the first showing release. Rym uses these id's inside the site so when researched ad [Albumxxxxxxxx] the release that has matching id shows up as the first search result. Then in two contacts with the site I managed to get the data of one release I needed. This meant that I had to contact the site for 700's times or more 
    for the remaining albums that I had and then merge this result with the old data. However in this approach rym sometimes asks for captcha tests that you have to enter manually, they are not that frequent but if you are not in front of the page where it happens you might loose some release's info. That is why I had to run this twice second one only for those that I did not get their data and merged the results. After all this I merged the results with my first attempt and reached the final and whole
    data.

    Something that I skipped in both of my approaches is that rym not only uses cloudflare but after that it runs it's own test therefore first having a dummy account and saving your cookies is almost a must. Then you will use these cookies in not only logging back into the site but occasional cloudflare checks not including captchas. Also there is a risk for you to get IP banned by cloudflare if you set wait time between requests too low.

    Scraping rym is a very exhausting struggle. I am not comfortable in sharing my scraped data due to rym's policies however I will leave you the code that I used to get the data and the json file that rym gives which is utilizedin order to do the scraping.

## How did I get the geography data
    The html file of the site at musicmap has a list of locations and artist id's and matches these locations to the id's. by parsing throug html code I first nested thelocation info and paired it with the artist ids then matched artist ids with given names. Then I tried to match as many of these with others in the data, but there
    were ones that naming convention did not match and especially operas with a lot of contributers were effected by this so I just find the artists in the release records that had no matching artist id nor geography data and since all url's were resolved by this point I just scraped these urls and resolved the artist id's.