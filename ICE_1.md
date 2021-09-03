#
import urllib.request
from bs4 import BeautifulSoup
import nltk
from nltk.corpus import stopwords
nltk.download('stopwords')

response = urllib.request.urlopen('https://en.wikipedia.org/wiki/SpaceX')
html = response.read()
soup = BeautifulSoup(html,"html5lib")
text = soup.get_text(strip=True)
tokens = [t for t in text.split()]
clean_tokens = tokens[:]
sr = stopwords.words('english')
for token in tokens:
    if token in stopwords.words('english'):
        clean_tokens.remove(token)
freq = nltk.FreqDist(clean_tokens)
freq.plot(10, cumulative='False')
##
1. Why do we use stopwords? Why stop words are not necessary for NLP frequency distribution.

**Answer**: Stopwords are the most common words that do not change the context of the text. They are actually useless. In NLP stop words are not necessary because we need the main context and they don’t have any positive or negative impact of it.
2. Based on high frequency words what information you can extract from the graph? 
Words which are repeated the most are words that by removing them, the main context would not change. 

**Answer**: So based on the high frequency words  illustrated on the graph, we can find the stop words. In this case, “The” is the most repetitive word.
3. Can you provide different visualization for frequency distribution? If yes, please perform. If no, why?

**Answer**: MonkeyLearn is another visualization tool. Simply by uploading a CVS file of your text, it creates word visualization in a fraction of second. This tool also lists words by the number of appearance in the text.

###
output picture:


<img width="411" alt="Screen Shot 2021-09-02 at 11 55 05 PM" src="https://user-images.githubusercontent.com/78449799/131954979-30f94529-d1fd-4adb-85d6-35483048be30.png">
