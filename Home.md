# Welcome to the CSCE-5290-NLP-ICE-1 wiki!

# Welcome to the CSCE-5290-NLP wiki!

## ICE-1

`from bs4 import BeautifulSoup`

#### The beautifulsoup is used for cleaning of the words from a given set 

`import urllib.request`

`import nltk`

`import matplotlib.pyplot as pieplot`

`from nltk.corpus import stopwords`

#### stop words are words that are generally not needed for doing the visualising in the NLP

`response = urllib.request.urlopen('https://en.wikipedia.org/wiki/SpaceX')`

#### The urllib.request.urlopen is used to open or crawl the targetted webpage

`html = response.read()`


`print(html)`

#### The output till above block is 
![](https://github.com/Govind007007/CSCE-5290-NLP/blob/c2d5f62e963f140a9837d3cd5f714ca70a3b27d5/op1.JPG)



#### used to check the values obtained to html

`soup = BeautifulSoup(html,"html5lib")`

#### in the soup variable in the above, the html word is removed from the extracted resulted text from the web page

`text = soup.get_text(strip=True)`

`print(text)`

![](https://github.com/Govind007007/CSCE-5290-NLP-ICE-1/blob/8b2730675c26a0c22e02aea3d419cf71bb207585/op2.JPG)

#### The output of above block

`tokens = [t for t in text.split()]`

#### text.split is used to split the text into tokens

`clean_tokens = tokens[:]`


`print(clean_tokens)`

![](https://github.com/Govind007007/CSCE-5290-NLP-ICE-1/blob/8b2730675c26a0c22e02aea3d419cf71bb207585/op3.JPG)

#### output after tokenising

`for token in tokens:`

    `if token in stopwords.words('english'):`

        `clean_tokens.remove(token)`
#### We have used the stopwords.words('english') to get the list of stop words in the english language and then we compared the resulted tokens with the #### existing set and removed the stopwords with the help of clean


`new_token = []`

`for f1 in clean_tokens:`
    `i=0`
    `for f2 in clean_tokens:`
        `if (f1 == f2):`
            `i=i+1`
        `if(i == 5):`
            `new_token.append(f1)`
            `break`
      ####the above codeblock is written inorder to eliminate the values of       

`freq = nltk.FreqDist(new_token)`
#### nltk.FreqDist is used to get the frequency distribution for the clean_tokens set



`freq.plot(10, cumulative=False)`


####The plot from matplotlib is used for plotting the graph
![](https://github.com/Govind007007/CSCE-5290-NLP-ICE-1/blob/8b2730675c26a0c22e02aea3d419cf71bb207585/op4.JPG)


