## Parser

### PreParser
The expected input of this tool is a .pdf file. The only way to process its content is through converting it on .txt format, for that reason we rely on [PyMuPdf](https://pymupdf.readthedocs.io/en/latest/).  
We preferred this particular library as it seems to perform better on files that have 2 columns, like the ones we are looking at in this case.

After the acquisition of the .txt file we perform a few correction steps.
* Reorder the first page
* Remove headers
* Edit possible conversion errors
* Merging lines split by "-"
* Merging lines to keep parenthesis content in one line

### Main Parser
Incorporating the above steps into the .txt file, the main Parser aims to split the text on structured form.
In other words, at this step we split the text into articles and the articles into paragraphs.  
For articles, we rely on the implementation of a really interesting project in the same broader field, named [gsoc2018-3gm](https://github.com/eellak/gsoc2018-3gm).

The paragraphs are obtained by spliting the article text on the numbering 1,2,3. For example:

```
Άρθρο 14
Διεύθυνση Προμηθειών 
και Διοικητικής Μέριμνας
1. Η Διεύθυνση Προμηθειών και Διοικητικής Μέριμνας 
έχει ως επιχειρησιακό στόχο τη διασφάλιση της ομαλής 
λειτουργίας του Υπουργείου με την έγκαιρη, αποτελεσματική και με διαφάνεια προμήθεια κάθε είδους υλικών 
και άυλων αγαθών με σύγχρονες διαδικασίες και με κριτήρια κόστους - οφέλους σύμφωνα με τις διατάξεις της 
κείμενης νομοθεσίας. 
2. Η Διεύθυνση Προμηθειών και Διοικητικής Μέριμνας 
συγκροτείται από τα ακόλουθα Τμήματα: 
α) Τμήμα Προμηθειών,
β) Τμήμα Διοικητικής Μέριμνας.
```

(on this article only the first two paragraphs are shown for the sake of space)

After carefully inspecting a plethora of such documents we concluded that usually:
* the Paragraph 1 describes **business objective/επιχειρησιακό στόχο** or **strategic purpose/στρατηγικό σκοπό**.
* the Paragraph 2 describes relations between units
* the rest of the paragraphs describe responsibities assignment

The part of text until the number 1 is called **Paragraph 0** and usually contains the title of the article.
In this case **Διεύθυνση Προμηθειών και Διοικητικής Μέριμνας**.
