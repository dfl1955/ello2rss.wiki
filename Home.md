# Welcome to the ello2rss wiki!

This was written in June 2015, the ello API is unstable so this may not work for long. It depends on the url http://ello.co/username.json serving up the feed in JSON. At the time of writing one had to be logged on to obtain the feed json. Who knows how long this will last. Also check the Known Errors section below, it's currently has a fatal bug for me. (No longer fatal).

## Running the program

`makerss.py -i filename > outputfile`

## Depends on 

Python, the shebang is #!/usr/bin/python

The element conversions are driven by a list called attributes, currently converting 'created_at' & 'body'.

## Known Errors

My first language is COBOL and it shows.

I skip any non-text elements.

Writing the link element into the RSS is not possible, the value is not held in the JSON file. This causes a lint fail, it seems LINK/GUID are mandatory attributes. I use [https://validator.w3.org](https://validator.w3.org) to check the syntax.

The lint test also picks up a bug on the output date attributes.

It looks like it's not handling multi element posts i.e. in my case those with a picture. It generates two title & decription attributes per item; another lint failure. 

There's another bug which is reported in stderr; this is feed dependent, it fails to translate a character for some reason. Also in some cases there's a bound check failure on manipulating the "Title", the code needs an exception handler.

## See also

[http://wiki.davelevy.info/json-to-xml/](http://wiki.davelevy.info/json-to-xml/)








