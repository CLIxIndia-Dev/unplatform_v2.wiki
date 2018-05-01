When you include an existing Open Story Tool (OST) activity in an unplatform bundle, you may need to also include its `.csst` and gallery files. You will know that you need to do this if you have an iframe in an ePub page, with an OST URL like:

```
/static/open-story-tool/index.html?gallery=Match_the_title&file=Match_the_title.csst
```

Where it includes the `gallery=` and `file=` URL parameters. To see what these parameters do, you can read the [OST documentation](https://github.com/CLIxIndia-Dev/open-story-tool/blob/master/README.md).

The exported ePub should contain both sets of files. You will need to do the following:

1) Move the `.csst` file so that it is in the root OST directory of unplatform
2) Move the gallery files so that the gallery folder is in the root OST directory of unplatform
3) Create a `files.json` file in the gallery directory that lists all of the required images

The result should look like (for the above URL):

```
unplatform_bundle/
  |- static/
     |- open-story-tool/
        |- Match_the_title.csst
        |- Match_the_title/
           |- A.png
           |- B.png
           |- C.png
           |- files.json
```

With the content of `files.json` being:

```
{"files": ["A.png", "B.png", "C.png"]}
```