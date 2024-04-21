# Webscraping using python

Welcome to my web scraping repo. What is contained in this repo is a jupyter notebook that contains the code that I wrote to scrape a popular online store here in south africa, i.e. everyshop. 

The code contains comments that describe what I am doing in each step, however this wiki will serve as a guide around how I went about finding the elements that I wanted to scrape. The base url that I used was below:
[everyshop filtered results](https://www.everyshop.co.za/catalogsearch/result/index/?q=tv)

A little about why I am doing this. This is just one part of a larger project. I am in the market for a new TV, so what I plan on doing is scraping pricing data for different TV models from the various web stores in the country and storing them in a database so I can do pricing comparisons. By scraping the data itself, it will allow me to filter out all the junk that normally pops up in the search results and look only at products that I am interested in.

So what does the page look like?:
![everyshop](https://github.com/Reaganramsarup/webscraping_python/blob/main/images/Screenshot%202024-04-21%20182445.png)


If you inspect the page, you will be able to find the tags that are of interest:
![html tags](https://github.com/Reaganramsarup/webscraping_python/blob/main/images/html.jpg)

Once you have found all the tags that are of interest, you can pull the elements you want using the functions available in beautiful soup:
![elements](https://github.com/Reaganramsarup/webscraping_python/blob/main/images/get%20elements.png)

And then all of this will write to a CSV file in which you can import to any database for further analysis:
![results](https://github.com/Reaganramsarup/webscraping_python/blob/main/images/Results.png)

