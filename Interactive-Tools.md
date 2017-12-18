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
  |- runkittyrun/  (biomechanic)
  |- Solar_System_Animation/
  |- StarLogoNova/
  |- turtle-blocks/
```

# Languages
For the tools that are multi-language (all except `open-story-tool`, `physics-video-player`, `turtle-blocks`), the tool content will automatically show up in the language that unplatform is configured to (in the school configuration page).

**NOTE** that the tool name in the UI (when selecting a tool from the list) depends on the **directory** name in `static`, so to localize that string, you have to change the actual directory name.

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