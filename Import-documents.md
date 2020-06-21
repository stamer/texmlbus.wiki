You can either upload documents (*Import/Manage &rightarrow; Upload files*). After upload, click on "*Import*" do import the documents into the system.

You can also create a subdirectory in `texmlbus/volume/articles` and copy documents there. Each article should be put in its own directory.
After copying articles to the destination, please perform *Import/Manage &rightarrow; Scan directory for documents* to import the documents.

You can either add simple .tex files or zip files. 

The zip files may have the following structure:

```
    file.zip (extract to same directory)
        main.tex
        image.png

    file.zip (extract to sub-directory)
        subdir
            main.tex
            image.png

    file.zip (several documents in sub-directory)
        article1
            main.tex
            image.png
        article2
            main.tex
            image.png
```