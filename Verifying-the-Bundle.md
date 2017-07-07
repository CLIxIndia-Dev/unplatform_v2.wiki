Once you've generated a bundle, you should test that it works.

If the initial page (after configuring the school) does not look like

![Unplatform user survey screen](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/unplatform_v2/imgs/start_page.png)

Then the CSS was not included in the build process. One common error is that `node-sass` was not linked properly. You can try `npm rebuild node-sass` or even just deleting the entire `ui/node_modules` folder and re-running the build script.

The following test steps and screenshots apply specifically to the Windows build, but similar results should appear for any platform.

# Bundle output structure
After you unzip the bundled `.zip` file, you should see the following files and directories.

![Unplatform bundle output file and folder structure](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/unplatform_v2/imgs/bundle_folder_structure.png)

At a minimum, you should see a `qbank` executable, and `unplatform` executable, a `.bat` launch script, and (on Windows) `DataExtractionScript.bat` and `zipjs.bat`. You should also see directories `unplatform`, `static`, and `modules`.

# Start the unplatform service
Click on the `unplatform_win32_ssl.bat` file to start the unplatform process. You should see a console window counting down 4 seconds, then three minimized applications appear in the Windows dock.

![Launch screen counting down 4 seconds](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/unplatform_v2/imgs/windows_countdown_console.png)

![Minimized windows icons in dock](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/unplatform_v2/imgs/minimized_icons_dock.png)

Chrome should automatically open to an Unplatform screen, as seen in the [field installation page](https://github.com/CLIxIndia-Dev/unplatform_v2/wiki/Field-installation-and-data-files).

If this is the first time you've launched the specific version of `unplatform`, you may get a firewall warning for both `unplatform` and `qbank`. You'll need to grant both applications access to the `Public` network.

![Windows firewall warning about unplatform](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/unplatform_v2/imgs/windows_firewall_warning.png)

# Download and Install qbank data
1) Download [this](https://www.dropbox.com/s/u5lg5llubbibkoe/webapps.zip?dl=0) `qbank` data dump
2) Unzip it and drag the resulting `webapps` folder into the `unplatform` folder, so that it is sibling to the `qbank` executable, like below.

![Putting the webapps data bundle next to the qbank executable](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/unplatform_v2/imgs/qbank_webapps_data.png)

# Download and Install unplatform modules
1) Download [this](https://www.dropbox.com/s/axf1h44amgpr451/modules.zip?dl=0) set of `unplatform` modules
2) Unzip it and drag the `modules` folder into the existing `modules` folder. Do **not** overwrite the existing `Tools` folder (the format of the tools has changed over time, and may not be compatible with older data).

![Putting the module data bundle next to the unplatform executable](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/unplatform_v2/imgs/unplatform_modules_data.png)

![Showing the folders inside of modules](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/unplatform_v2/imgs/unplatform_modules_data_detail.png)

# Configure the school
If this is the first time running the bundle, you may have to configure the school settings, as shown in the [field installation page](https://github.com/CLIxIndia-Dev/unplatform_v2/wiki/Field-installation-and-data-files).

# Navigating to a lesson
In Chrome, navigate to `Teacher -> 1 -> Select Subject -> English Beginner -> Class 9 -> Unit 1`. It should look like the page below.  If the subject `English Beginner` isn’t displayed, you haven’t successfully downloaded and installed the `qbank` data described in the section above. 

![Selecting lessons from Unit 1](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/unplatform_v2/imgs/lesson_select_page.png)

# Trying activities
Select `Lesson 0`. You should now see a list of activities.

![View of the activities in Lesson 0](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/unplatform_v2/imgs/lesson_0_teacher_talk.png)

Click `Story Time` in the left-hand activity navigation menu. You should be able to play / pause / seek the video.

Click `Let's Talk` in the left-hand activity navigation menu.

![Lesson 0 Let's Talk activity](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/unplatform_v2/imgs/lesson_0_lets_talk.png)

Clicking `Option A` should take you to a new page, where you should be able to play / pause / seek the audio element. Scroll down. At the bottom of the page there should be a `Record` assessment. If it does not look styled, there was an issue with the build.

Press `Record` and say something into your microphone. After you hit `Stop`, you should be able to listen to your recording and the UI should update to show the length of your recording. Clicking `Save File` should spin for awhile, then show a green checkbox.

![Lesson 0 Let's Talk Record assessment question after submission](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/unplatform_v2/imgs/lesson_0_lets_talk_submit.png)

Clicking `Option B` should take you to a different page. Reload the page, navigate back to `Let's Talk`, and select `Option B`.

Click `OST` in the left-hand activity navigation menu. The screen should look like below, if not, the build did not work.

![Open Story Tool embedded in an activity](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/unplatform_v2/imgs/lesson_0_ost.png)

Click `CLIx Time` in the left-hand activity navigation menu. There should be a series of 7 questions.

![clix time assessment questions](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/unplatform_v2/imgs/lesson_0_clix_time.png)

Try clicking `Check Answer` without selecting a response. You should be prompted to select a choice, first. Go through the questions and answer some correctly, some incorrectly. For both results, you should get relevant feedback.

![clix time correct answer feedback](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/unplatform_v2/imgs/lesson_0_clix_time_right_answer.png)

![clix time incorrect answer feedback](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/unplatform_v2/imgs/lesson_0_clix_time_wrong_answer.png)

Right answers should let you move on to the next question.

Make sure the audio plays for each question.

At the end of the assessment, click the `Finish` button. Doing so should bring up a `Thank You` screen.

![Clicking the finish button at the end of the assessment](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/unplatform_v2/imgs/lesson_0_clix_time_finish.png)

![Thank you message for finishing the assessment](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/unplatform_v2/imgs/lesson_0_clix_time_thank_you.png)

Now we can try the `Word Play` activity, in the left-hand activity navigation menu. The words should drag and snap together once you drag them onto the blue bar. You should also be able to record / save an audio file of you reading the sentence out load.

![Movable Word Sandbox activity](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/unplatform_v2/imgs/lesson_0_word_play.png)

Now click the `Reflections` activity, in the left-hand navigation menu. You should get two identical sets of questions, one for Student A and another for Student B. For each of the questions, you should be able to select and submit any answer.

![Set of two student reflection questions](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/unplatform_v2/imgs/lesson_0_reflection.png)

# Testing the Tools
In the top-right navigation menu, select the `Choose Tool` link.

![List of the available tools in the unplatform](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/unplatform_v2/imgs/tool_selection_page.png)

Click through each tool -- the tool should appear with a header navigation menu, as shown in these images.

![Geogebra tool, with the unplatform nav](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/unplatform_v2/imgs/geogebra_tool_page.png)

![Open Story Tool, with the unplatform nav](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/unplatform_v2/imgs/ost_tool_page.png)

![Physics video player, with the unplatform nav](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/unplatform_v2/imgs/physics_video_player_tool_page.png)

![Police Quad game, with the unplatform nav](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/unplatform_v2/imgs/police_quad_tool_page.png)

![Turtle Blocks, with the unplatform nav](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/unplatform_v2/imgs/turtle_blocks_tool_page.png)