# Summary of my Project so far (May 18th)

So currently on my website, I have:

    1. A most recent widget which shows 3 of the most recent service activities posted on the website
    2. A search bar that allows the user to specify which subsection the service activities he/she wants are 
       from
    3. A create listings page using Firebase
    4. Some pretty cool css effects 

As you can see a lot of stuff that I mentioned in the original design plan wasn't implemented in my website. This was due time issues and some concept issues that I faced. Here is a log of changes that I made and the reasoning behind them:

1. I did not create a built in web-scrapper for the website, as I thought it was going to waste time and power on the website if I made the web-scrapper built in to it. Therefore, I decided to create a separate Node.js and Cheerio.js program on the side which I am going to run daily to web-scrape information and append to my database. The website that I built can just use the data stored in the database to operate.

2. Not using React.js in my final copy. So despite spending the majority of my time programming using React.js and learning how to incorporate it with Firebase's realtime database, I decided to not use it in my final copy, as I simply couldn't upload the React.js files onto github and get it working properly. Also, I realised that for my website, React.js was probably overkill, as I only needed to get and search through a database, and not creating a social media app. So using the last couple of days, I converted/re-did my entire React.js work into regular JS in order to make it publishable on github wiki. 

Overall, due to time issues and having to re-do my entire project to be able to publish it on Github, I didn't really achieve as much as I wanted for my website. But I guess this is life and things happens.


