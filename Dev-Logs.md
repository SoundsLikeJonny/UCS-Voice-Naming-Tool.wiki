# Log: Update July 5, 2022

Came across a simple Material theme to apply to the UI.

![image](https://user-images.githubusercontent.com/12196935/177302031-30caf03a-3563-4ca1-b6ad-2d848e5e71c5.png)


# Log: Update July 2, 2022

Some more UI updates today!

I'm thinking that we could have this temp filename that visually shows what fields will be added/removed and will show what requires manual input, what will be using speech-to-text, and what's optional.

I've also included a section to manually override the CatID if the user wishes

![ezgif-2-fdb8a50b10](https://user-images.githubusercontent.com/12196935/177016882-6ec8c2bd-83b6-4648-9d7d-7d2d09153636.gif)


On the settings page, I've added a place to input the UCS .csv files if users wish to use a customized file.

![image](https://user-images.githubusercontent.com/12196935/177016762-d1f2ce52-6a13-449b-b6a8-462463f349bb.png)

Thanks for reading!


# Log: Update July 1, 2022

Lots of ideas have been pouring out in the past couple of days. From different functionality, to how we'll be handling automated unit testing, to prompting the user for third-party consent relating to the voice tech, to how we'll be attempting to speed up the analysis time, how we can handle errors, how we can create a global error correction model, a local one...AI correction? Persistent settings? A better UI design?

I took some time to look into some of the libraries that will be used in making this tool. SpeechRecognition is a Python module that has a few APIs that we can use to handle the speech-to-text bulk of the tool. There are a few things to look into before solidifying that. What are the legal implications behind sharing a user's voice with the companies that make these APIs? More to research.

There are a couple of other modules to look into as well. PyAudio for general audio manipulation, and another one that can detect spaces of noise between speech.

As for the UI, I've added a few more fields today:
- A field to specify whether to only analyze the start or end of files (as a way of saving time). Up to 120 seconds.
- A field to specify an area to analyze for text, based on the user's chosen Start and End markers.
- A field for custom take markers. Not exactly sure what for yet. Make to split the file into multiple files based on takes?
- A customizable FXName template that can attempt to label the file FXName based on chosen wildcards that can insert certain text if found in the speech

![image](https://user-images.githubusercontent.com/12196935/176991157-fcb7c507-62c8-4eaf-9d1c-5ea9c286e44b.png)

I've also changed the color of the Drag & Drop section.

That's all for now! More to come soon.


# Log: Update June 29, 2022

After my initial Slack conversation with Tim, I created this GitHub page. I immediately got to thinking about all of the different ways that we would be able to overcome some of the challenges of text to speech. 

I made it clear that at this moment I am just looking into the feasibility of some of the tech behind this tool. I know that this tool won't be usable to all people in all cases, but I'm hoping that a lot of people can at least find some use. 

I'm familiar with a bit of the speech-to-text technology, I'm familiar with python, I've programmed UI, and I think I have a clear vision of where I'd like to take this tool. 

Currently, I've worked on establishing some short-term, project goals. I put a good amount of these goals into my GitHub project for tracking and have established a milestone to have a proof of concept finished by July 19th. 

As for the tool itself, at the moment I have made a simple UI, with a drag-and-drop area, and some fields to enter the different category information. 

![image](https://user-images.githubusercontent.com/12196935/176575727-16560931-d112-45b3-a5c8-7a7d859fa5a8.png)


I had some difficulty trying to get python to compile within pycharm, and I've been trying to understand how to submit to GitHub since my experience is mainly with perforce. 

Excited about where we will be in the coming weeks!