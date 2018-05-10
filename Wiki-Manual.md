### 1. Contributing to this Wiki
You can do this in two ways:
* In a web browser
* By cloning the wiki like any other repo:  
`git clone https://github.com/threem-project/car-rental-app.wiki.git`  
Edit locally, commit as usual. You can work with branches, but only changes pushed to `master` will be online. This is the **only** way to add images or files to the Wiki.

### 2. Useful links:
* [GitHub Wiki documentation](http://help.github.com/articles/about-github-wikis/)
* [Markdown - basics](https://guides.github.com/features/mastering-markdown/)  
* [Markdown - Tips & tricks](https://github.com/adam-p/markdown-here/wiki/Tips-and-Tricks)

### 3. Useful tags & style syntax
* New line -> double space at end of line + `Enter`
* Heading anchors -> To create an anchor to a heading add "-" characters between each word in the heading and wrap the value in brackets (#some-heading-text), so your link should look like: `[link text](#heading-text)`.  
Special characters are removed, so heading "Tips & tricks" will be linked by `[link text](#tips--tricks)`.

### 4. Editing Table of content (right-side menu)
We style it using a _Sidebar page:
[[resources/images/wiki_editing_sidebar.jpg]]

### 5. Images, documents and other attachments
Our wiki repo structure is:

```
car-rental-app.wiki
│   Home.md
│   Wiki-Manual.md    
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

Put all files into respective folders. This can only be done with a locally cloned repo. After pushing changes to master, you can embed the files here using their relative paths e.g. `/resources/images/image1.jpg`

**Example Markdown syntax:**

* Embedding image (relative path)  
`[[resources/images/image1.jpg|alt text]]`  
* Embedding image (absolute path)  
`![alt text](https://github.com/threem-project/car-rental-app/wiki/resources/images/image1.jpg)` 
* Embedding a file (relative path)  
`[Link text](resources/files/doc2.txt "file description")`
