# Introduction
Unplatform is a simple, standalone LMS-like platform, that uses ePubs as the content source. It was developed to support the [CLIx](https://clix.tiss.edu) project in India. Assessments are managed by [qbank](https://github.com/CLIxIndia-Dev/qbank-lite) and rendered / authored by [open_assessments](https://github.com/CLIxIndia-Dev/OpenAssessmentsClient), both of which are automatically fetched as part of the `unplatform` build process.

There are several ways in which you could use `unplatform` (in online or offline modes). You could mix and match any combination of the following in a single `unplatform` distribution, with UI support for English, Hindi, and Telugu content.

* ePub2 reader for distribution of text / audio / video content.
* Interactive OER tools.
* Assessments for 11 question types.

You can find more detailed instructions on how to build `unplatform` for those configurations in this [wiki page](https://github.com/CLIxIndia-Dev/unplatform_v2/wiki/Bundling-unplatform). Note that the CLIx project uses all three features.

A demo of the system can be found at https://unplatform.mit.edu.

# Wiki Content
1. [Repository structure](https://github.com/CLIxIndia-Dev/unplatform_v2/wiki/Repository-structure).
2. [Software components](https://github.com/CLIxIndia-Dev/unplatform_v2/wiki/Software-Components).
3. [Developing / testing locally](https://github.com/CLIxIndia-Dev/unplatform_v2/wiki/Developing-and--testing-locally).
4. [Bundling / Build Options](https://github.com/CLIxIndia-Dev/unplatform_v2/wiki/Bundling-unplatform).
   - [Basic Bundle](https://github.com/CLIxIndia-Dev/unplatform_v2/wiki/Creating-a-Basic-Bundle).
   - [Final Distributable](https://github.com/CLIxIndia-Dev/unplatform_v2/wiki/Creating-a-Final-Distributable).
5. [Field installation and data files](https://github.com/CLIxIndia-Dev/unplatform_v2/wiki/Field-installation-and-data-files).
6. [Verifying the basic bundle](https://github.com/CLIxIndia-Dev/unplatform_v2/wiki/Verifying-the-Bundle).
7. [Interactive tools](https://github.com/CLIxIndia-Dev/unplatform_v2/wiki/Interactive-Tools).
8. [Managing SSL certificates](https://github.com/CLIxIndia-Dev/unplatform_v2/wiki/SSL-Certificates).