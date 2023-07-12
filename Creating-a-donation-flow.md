# Creating your own donation flow

The donation flow is at the heart of Port, and is at the core of a data donation study. 
It is the step where the participant is actually going to donate their data, after the participant requested and received their data. 

This process goes roughly as follows:

1. The participant goes to your Port app in a browser
2. The participant is prompted to submit their data download package (DDP)
3. A Python script you wrote, extracts the data you need for your research
4. That data gets prestend to the participant on screen
5. The participants decides to donate and you receive the data 


## How does Port work?

Port is in essence a toolkit with which you can build your own data donation flow.

**The idea behind Port**
It has been designed in such a way, because each data donation study is different: researchers are interested in different packages and researchers are interested in different data. 

This toolkit approach has several benefits:

1. It allows for a bespoke experience for the participant
2. You can extract (and possibly aggregate) the data you need for you study, which we think is important and is often required by your ethical review board or data privacy officer.

These benefits come at the cost of added complexity, compared to a one size fits all approach that extracts most or all data from the researcher.


**The design of Port**
As aforementioned, Port is a toolkit with which you can build your own data donation study. Port contains reusable components (such as: a screen that prompts the participant to submit their DDP and a screen with tables that the participants need to review prior to donation), that you can use and combine in creative ways to make your own study.

These components can be used by a Python script that is created by the researcher. This works as follows:

1. The python script determines which user interface (UI) component needs to be shown to the participant
2. The result from the UI

