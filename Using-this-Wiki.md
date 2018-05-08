### 1. Updating
You can do this in two ways:
* In a web browser
* By cloning the wiki like any other repo:  
`git clone https://github.com/threem-project/car-rental-app.wiki.git`  
Edit locally, commit as usual. You can work with branches, but only changes pushed to `master` will be online. This is the **only** way to add images or files to the Wiki.

### 2. Useful links:
* [**GitHub Wikis** Documentation](http://help.github.com/articles/about-github-wikis/)
* [**Markdown** text styling](https://guides.github.com/features/mastering-markdown/)

### 3. Useful tags & style syntax
* New line -> double space at end of line + `Enter`

### 4. Editing Table of content (right-side menu)
We style it using a _Sidebar page:
![illustration regarding editing the sidebar](https://github.com/threem-project/car-rental-app/wiki/resources/images/wiki_editing_sidebar.jpg)  

[[resources/images/wiki_editing_sidebar.jpg]]

### 5. Images, documents and other attachments
Our wiki repo structure is:

```
car-rental-app.wiki
│   Home.md
│   Using-this-Wiki.md    
│   ...    
│
└───resources
│   └───documents
│   │         doc1.pdf
│   │         doc2.txt
│   │         doc3.doc
│   │         ...
│   └───files
│   │         file1.sql
│   │         file2.sh
│   │         ...
│   └───images
│           image1.jpg
│           image2.png
│           image1.gif
│           ...
```

Put all files into respective folders. This can only be done with a locally cloned repo. After pushing changes to master, you can embed the files here using their relative path e.g. `../resources/images/image1.jpg`

Example Markdown syntax (relative path):  
`![alt text](../resources/images/imagename.jpg)`  
<span style="color:red">doesn't work!</span>  
Example Markdown syntax (absolute path):  
`![alt text](https://github.com/threem-project/car-rental-app/wiki/resources/images/imagename.jpg)`
