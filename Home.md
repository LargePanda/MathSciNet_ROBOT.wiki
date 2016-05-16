<h1 align="center">MathSciNet Robot</h1>

MathSciNet Robot is a scrapper of MathScinet to get publication information from the webpage. 

### Installation
Python packages   
```
    pip install BeautifulSoup
    pip install pickle
    pip install pyprind
    pip install scrapy
```
### Example
**1. Get publication list of an author**
```python
### Professor Steven Bradlow's mathscinet ID is '304864'
mathscinet.find_papers('304864')
```
then we get the following output:
```python
[{'article_id': u'MR3323627',
  'article_link': u'/mathscinet/search/publdoc.html?extend=1&pg1=INDI&s1=304864&vfpref=html&r=1&mx-pid=3323627',
  'article_title': u'Bradlow, Steven B.;Garc\xeda-Prada, Oscar;Gothen, Peter B.Higgs bundles for the non-compact dual of the special orthogonal  group.Geom. Dedicata175(2015),1\u201348. (Reviewer: Peter G. Dalakov)14H60 (53C07 58D29)',
  'authors': [u'304864', u'341742', u'355366'],
  'year': 2015},
 {'article_id': u'MR3147201',
  'article_link': u'/mathscinet/search/publdoc.html?extend=1&pg1=INDI&s1=304864&vfpref=html&r=2&mx-pid=3147201',
  'article_title': u'Biswas, Indranil;Bradlow, Steven B.;Jacob, Adam;Stemmler, MatthiasAutomorphisms and connections on Higgs bundles over compact K\xe4hler  manifolds.Differential Geom. Appl.32(2014),139\u2013152. (Reviewer: Antonella Nannicini)53C07 (32L05 32Q15)',
  'authors': [u'340073', u'304864', u'855479', u'976054'],
  'year': 2014},
...
```
**2.  Get publications that cite this paper**
```python
```
**3.  Get publications cited by this paper**
```
```
### Reference

