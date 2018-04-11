There are three curriculum models for StarLogoNova that are to be used by students, but not modified -- students are expected to create their own "remixes" and play with those. These are "locked" models, and they are:

* Anemia 1
* Anemia 2
* Fish Algae

In early versions of unplatform, they were included as "frozen" StarLogoNova static pages -- this allowed students to play with the models, but not save any changes.

With version `2.3.0` now incorporating StarLogoNova Lite, students can remix and save their changes to any projects, or even create their own projects from scratch.

This page describes how to migrate the three locked models from the static pages into the new unplatform data store.

# Importing Locked Models



# Adding Locked Models to the Tools page
The current version of unplatform includes a generic `StarLogoNova` selector in the `Tools` page.

![Tools page with generic StarLogoNova button](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/unplatform_v2/imgs/star-logo-nova/sln-generic-button.png)

When you open that, you will get a list of projects with the `locked` ones at the top. All projects are sorted with the most recently edited ones at the top of the list.

![Generic StarLogoNova editor in unplatform with list of projects](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/unplatform_v2/imgs/star-logo-nova/generic-editor-in-unplatform.png)

If you would like to get direct links to the three locked models, you can include a new `Tools` directory + `index.html` file that points to the specific model ID.

**NOTE** this means that these specific StarLogoNova "Tools" are tied to a specific qbank data set, and will only work with that data set. You must make sure that they are distributed together!

1. Create a directory in `modules/Tools`, where the name is what will appear in the interface. For example, `modules/Tools/StarLogoNova - Anemia 1`.

2. Inside of that directory, create a file called `index.html`.

![Finder window showing where to create the new directory and index.html file](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/unplatform_v2/imgs/star-logo-nova/locked-model-tool-path.png)

3. Now get the ID of the locked model. You can find this by opening up the model in the `StarLogoNova` editor directly (not via the `Tools` button), and parsing the URL.
   * Navigate to `/editor` of your unplatform installation, like https://unplatform.mit.edu/editor.
   * Select the locked model from the pop-up window.
   * When the locked model opens, the URL should look like: `https://localhost:8888/editor?id=assessment.AssessmentTaken%3A5ace2054828a12b3a763780f%40ODL.MIT.EDU`
   * The string `assessment.AssessmentTaken%3A5ace2054828a12b3a763780f%40ODL.MIT.EDU` is the model's ID and will be used in the next step.

4. Edit `index.html` to include an `iframe` code. In the `src` attribute, make sure to use the ID string from step 3:

```
<iframe title="StarLogoNova - Anemia 1" name="frame" frameBorder="0" src="/editor?id=assessment.AssessmentTaken%3A5ace2054828a12b3a763780f%40ODL.MIT.EDU" style="position: absolute; left: 0; top: 0; width: 100%; height:100vh;" allowfullscreen></iframe>
```

5. Now when you load the `Tools` page, the specific StarLogoNova model should appear.

![The new StarLogoNova - Anemia button appears in the list of Tools](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/unplatform_v2/imgs/star-logo-nova/sln-anemia-button.png)

6. Clicking that button will open that model directly in StarLogoNova.

![Anemia model opens directly in unplatform](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/unplatform_v2/imgs/star-logo-nova/locked-model-in-unplatform.png)
