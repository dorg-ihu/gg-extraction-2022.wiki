
It is common after the publication of an official document to find future amendments on new releases that partly alternate its content.
Since it is essential for a user to be able to track the latest valid condition of the document, we rely on the exceptional effort done by [kodiko](https://www.kodiko.gr/).  
On this website one can find the amendments of a document as well as the source of their publication.  

We use scraping methods based on selenium library to access the content.  
The user initially needs to create an account on the website and manually track the URLs of interest.

```python amendments_detector.py --filepath https://www.kodiko.gr/nomothesia/document/308558 --email example@example.com --password --br firefox```

The supported browsers for this module are **chrome** and **firefox**.