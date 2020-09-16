[Tesseract Documents](https://github.com/tesseract-ocr/tesseract/wiki)

[OCR on OS X with tesseract](https://gist.github.com/henrik/1967035)

```bash
# install imagemagick
brew install imagemagick

brew install tesseract

# list available languages
tesseract --list-langs

# Install more languages
brew install tesseract-lang

# Make sure the input image is a grayscale .tif and fairly large. ~500x150 was too small, while ~2000*500 worked very well.
convert input.png -resize 400% -type Grayscale input.tif

# OCR it. The default language is English. Language codes are 3 chars per man tesseract & this creates output.txt
tesseract -l eng input.tif output
```
|Section | Meaning |
|---|---|
| [THING] | THING is optional. |
| &#x3C;THING&#x3E; | THING is mandatory (required) |
| THING ... |  THING can be repeated (limitlessly) |
| THING1 or THING2 | Use THING1 OR THING2. Not Both. |
| THING | [Notice the Italics] Replace THING with whatever is appropriate. |



```bash
#!/bin/sh
for file in ./*.png; do
    filename=$(basename -- "$file")
    filewithoutext="${filename%.*}"
    echo "$filename  -----" "----- $filewithoutext"
    convert $file -resize 400% -type Grayscale $filewithoutext.tif
    tesseract -l eng $filewithoutext.tif $filewithoutext
    # convert input.png -resize 400% -type Grayscale input.tif
done
```