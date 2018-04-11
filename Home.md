# Introduction
Unplatform is a simple, standalone LMS-like platform, that uses ePubs as the content source. It was developed to support the [CLIx](https://clix.tiss.edu) project in India. Assessments are managed by [qbank](https://github.com/CLIxIndia-Dev/qbank-lite) and rendered / authored by [open_assessments](https://github.com/CLIxIndia-Dev/OpenAssessmentsClient), both of which are automatically fetched as part of the `unplatform` build process.

There are several ways in which you could use `unplatform` (in online or offline modes). You could mix and match any combination of the following in a single `unplatform` distribution, with UI support for English, Hindi, and Telugu content.

* ePub2 reader for distribution of text / audio / video content.
* Interactive OER tools.
* Assessments for 11 question types.

You can find more detailed instructions on how to build `unplatform` for those configurations in this [wiki page](https://github.com/CLIxIndia-Dev/unplatform_v2/wiki/Bundling-unplatform). Note that the CLIx project uses all three features.

A demo of the system can be found at https://unplatform.mit.edu.

**NOTE** unplatform includes a built-in web server, and the instructions for building / bundling assume that you will use unplatform with its internal web server, typically on a low-resource computer that is not hosting typical web server software (like Apache or Nginx). If you wish to take advantage of commercial / production web server software, then you will need to build and configure unplatform from source code instead of using the basic bundle. Some configuration [details and examples are provided](https://github.com/CLIxIndia-Dev/unplatform_v2/wiki/Configuring-with-WSGI-web-server).

# Getting Started
First, you should get a better understanding about what unplatform is and its components, to figure out if this project will work for you. Read up on its [software components](https://github.com/CLIxIndia-Dev/unplatform_v2/wiki/Software-Components) and [usage options](https://github.com/CLIxIndia-Dev/unplatform_v2/wiki/Bundling-unplatform). You can then create a distributable format that works for your project.

If you're a developer, you can learn more about how the [repository is structured](https://github.com/CLIxIndia-Dev/unplatform_v2/wiki/Repository-structure) and how you can [build / bundle the code](https://github.com/CLIxIndia-Dev/unplatform_v2/wiki/Bundling-unplatform).

# Wiki Content
1. High level project overview
   - [Components](https://github.com/CLIxIndia-Dev/unplatform_v2/wiki/Software-Components).
   - [Interactive tools](https://github.com/CLIxIndia-Dev/unplatform_v2/wiki/Interactive-Tools).
2. For developers
   - [Repository structure](https://github.com/CLIxIndia-Dev/unplatform_v2/wiki/Repository-structure).
   - [Developing / testing locally](https://github.com/CLIxIndia-Dev/unplatform_v2/wiki/Developing-and--testing-locally).
   - [Bundling / Build Options](https://github.com/CLIxIndia-Dev/unplatform_v2/wiki/Bundling-unplatform).
     - [Basic Bundle](https://github.com/CLIxIndia-Dev/unplatform_v2/wiki/Creating-a-Basic-Bundle).
     - [Final Distributable](https://github.com/CLIxIndia-Dev/unplatform_v2/wiki/Creating-a-Final-Distributable).
   - [Field installation and data files](https://github.com/CLIxIndia-Dev/unplatform_v2/wiki/Field-installation-and-data-files).
   - [Verifying the basic bundle](https://github.com/CLIxIndia-Dev/unplatform_v2/wiki/Verifying-the-Bundle).
   - [Managing SSL certificates](https://github.com/CLIxIndia-Dev/unplatform_v2/wiki/SSL-Certificates).
   - [Working with WSGI and production web servers](https://github.com/CLIxIndia-Dev/unplatform_v2/wiki/Configuring-with-WSGI-web-server).
   - [Importing StarLogoNova models](https://github.com/CLIxIndia-Dev/unplatform_v2/wiki/Importing-Locked-StarLogoNova-Models).