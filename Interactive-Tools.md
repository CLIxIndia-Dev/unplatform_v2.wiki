The full list of interactive tools is a subset of the tools [listed on the bundling unplatform wiki page](https://github.com/CLIxIndia-Dev/unplatform_v2/wiki/Bundling-unplatform). These tools are games, animations, and simulations that teach users various topics. They are:

1. [Police Quad](https://github.com/CLIxIndia-Dev/policequad).
2. [Run kitty run](https://github.com/CLIxIndia-Dev/runkittyrun).
3. [Physics video player](https://github.com/CLIxIndia-Dev/physics-video-player).
4. [Open story tool](https://github.com/CLIxIndia-Dev/open-story-tool).
5. [Turtle blocks](https://github.com/CLIxIndia-Dev/turtle-blocks).
6. StarLogoNova simulations.
7. [Rotation of Earth Animation](https://github.com/CLIxIndia-Dev/Rotation_of_Earth_Animation).
8. [Motions of the Moon](https://github.com/CLIxIndia-Dev/Motions_of_the_Moon_Animation).
9. [Planet Trek](https://github.com/CLIxIndia-Dev/Astroamer_Planet_Trek_Activity).
10. [Element Hunt](https://github.com/CLIxIndia-Dev/Astroamer_Element_Hunt_Activity).
11. [Solar System Animation](https://github.com/CLIxIndia-Dev/Solar_System_Animation).
12. [Moon Track](https://github.com/CLIxIndia-Dev/Astroamer_Moon_Track).
13. [Ratio Patterns](https://github.com/CLIxIndia-Dev/Ratio-Patterns).
14. [Ice Cubes in Lemonade](https://github.com/CLIxIndia-Dev/Ice-cubes-in-lemonade).
15. [Food Sharing](https://github.com/CLIxIndia-Dev/food_sharing_tool).

These are all located in the `static` directory, each under its own subdirectory:

```
static/
  |- Astroamer_Element_Hunt_Activity/
  |- Astroamer_Moon_Track/
  |- Astroamer_Planet_Trek_Activity/
  |- food_sharing_tool/
  |- Ice-cubes-in-lemonade/
  |- Motions_of_the_Moon_Animation/
  |- open-story-tool/
  |- physics-video-player/
  |- policequad/
  |- Ratio-Patterns/
  |- Rotation_of_Earth_Animation/
  |- runkittyrun/
  |- Solar_System_Animation/
  |- StarLogoNova/
  |- turtle-blocks/
```

For these tools to appear in the unplatform Tools splash screen (as below), you have to provide an `iframe` wrapper. These wrappers allow some flexibility in automatically selecting a [language subdirectory](#languages) depending on the unplatform configuration.

![Tools screen where you can pick from many interactive tools](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/unplatform_v2/imgs/architecture/tools-splash.png)

Example `iframes` can be found in [the modules/Tools directory](https://github.com/CLIxIndia-Dev/unplatform_v2/tree/master/modules/Tools) of the repository.

# Languages
For the tools that are multi-language (all except `open-story-tool`, `physics-video-player`, `turtle-blocks`), the tool content will automatically show up in the language that unplatform is configured to (in the school configuration page).

**NOTE** that the tool name in the UI (when selecting a tool from the list) depends on the **directory** name in `static`, so to localize that string, you have to change the actual directory name.

For example, `Ice Cubes in Lemonade` has [three language folders](https://github.com/CLIxIndia-Dev/Ice-cubes-in-lemonade): `en`, `hi`, and `te`, which all show up in `static/Ice-cubes-in-lemonade/` after running the basic build script. [Its corresponding iframe file](https://github.com/CLIxIndia-Dev/unplatform_v2/blob/master/modules/Tools/Ice%20Cubes%20in%20Lemonade%20-%201/index.html) in `modules/Tools/` provides a template string:

```
<iframe
  title="Ice Cubes in Lemonade Activity 1"
  name="frame"
  frameBorder="0"
  src="/static/Ice-cubes-in-lemonade/${lang}/Activity1/index.html"
  style="position: absolute; left: 0; top: 0; width: 100%; height:100vh;"
  allowfullscreen>
</iframe>
```

With parameter `${lang}` that selects the `index.html` file from the appropriate folder. This `${lang}` value corresponds to the language that unplatform is configured for. So if unplatform is configured for Telugu, when it renders the tool page, the actual `iframe` code will be:

```
<iframe
  title="Ice Cubes in Lemonade Activity 1"
  name="frame"
  frameBorder="0"
  src="/static/Ice-cubes-in-lemonade/te/Activity1/index.html"
  style="position: absolute; left: 0; top: 0; width: 100%; height:100vh;"
  allowfullscreen>
</iframe>
```

# Accessing Tools Directly
For some `gstudio` lessons, they reference the tools directly instead of asking the students to navigate to the `Tools` page and selecting a tool. Depending on if the tool has been localized or not, the URL can be calculated from the base unplatform URL. For example, `open-story-tool` is not localized, so its URL will be:

```
https://localhost:8888/static/open-story-tool/index.html
```

For a localized tool, like `Ice-cubes-in-lemonade`, you need to match the folder structure:

```
https://localhost:8888/static/Ice-cubes-in-lemonade/{two-digit-locale}/Activity1/index.html
```

Basically, you have to find the exact `index.html` file in the `static` directory in a bundled version of unplatform, and link to that. In general, the format is:

```
https://localhost:8888/static/<GitHub repository name>/<path to the desired index.html file>
```