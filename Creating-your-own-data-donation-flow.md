# Creating your own donation flow

The donation flow is at the heart of Port, and is at the core of a data donation study. 
It is the step where the participant is actually going to donate their data.

The data donation flow goes as follows:

1. The participant goes to your Port app in a browser
2. The participant is prompted to submit their data download package (DDP)
3. A Python script you wrote, extracts the data you need for your research
4. That data gets presented to the participant on screen
5. The participants decides to donate and you receive the data 

## How does Port work?

**The idea behind Port**
Port is in essence a toolkit with which you can build your own data donation flow.
Port is designed as a toolkit because researchers need to tailor the data donation flow to their own interests; they interested in different DDPs and are interested in different data within those DDPs.

This toolkit approach has several benefits:

1. It allows for a bespoke experience for the participant
2. You can extract (and possibly aggregate) the data you need for you study, which we think is important in order to preserve the privacy of the participant and is often required by your ethical review board or data privacy officer.

These benefits come at the cost of added complexity compared to a one size fits all approach that extracts most or all data from the participant.

**The design of Port**
Port contains reusable components (such as: a screen that prompts the participant to submit their DDP and a screen with tables that the participants need to review prior to donation) that you can use and combine in creative ways to make your own study.
These components are combined in a Python script that is created by the researcher. 

On a high level the script works as follows:

1. The Python script determines which user interface (UI) component needs to be shown to the participant
2. Whenever the participant is done interacting with the UI component, the result of that interaction is returned to the script
3. The script handles the return result en determine the next UI component that the participant needs to see or interact with, go back to step 1 until the end of the donation flow

**The architecture of Port**
Port is a web application (build with [React](https://react.dev/) and [Pyodide](https://pyodide.org/en/stable/)) that completely runs in the browser of the participant. 
The Python script and the UI components will run completely in the browser of the participant.
Data is only sent to the server upon the participant clicking a consent button.


## Start writing your first data donation flow script

After you have forked or cloned and installed [Port](https://github.com/eyra/port) (see [instruction](https://github.com/eyra/port/wiki/Installation)) you can start creating your own donation flow. 

You can create your own study by changing and/or adapting the code in the following directory `port/src/framework/processing/py/port/`
This directory contains the following files:

* `script.py`: Contains your donation flow logic 
* `api/props.py`: Contains all the UI elements you can use
* `api/commands.py`: Contains the Render and the Donate commands
* `main.py`: The main driver of you donation flow, you don't need to touch this file

### `script.py`

`script.py` is the most important file and the one we will be working with. 

Lets look at a full example of a `script.py`. In this example we will be extracting data from a fictional twitter DDP. 
Participants are asked to submit a zip file (any zip file will do in this case), and we will extract the file names and some meta data from this zip file. 
In a real study you would extract something substantial from the data.

`script.py` must contain a function called `process` this function determines the whole data donation flow from start to finish (Which screens the participant will see and in what order, and what kind of data extraction will take place). 
If you want to follow along, you can find the example [here](https://github.com/trbKnl/port-example).

In this example process defines the following data donation flow:

1. Ask the participant to submit a zip file
2. Perform validation on the submitted zip file, if not valid return to step 1
3. Extract the data from the submitted zip file
4. Render the extract data on screen in a table
5. Send the data to the data storage upon consent

Although these can vary per data donation flow, they will be more or less similar.

Below you can find the annotated example `process` function: 

```python
# script.py
import port.api.props as props
from port.api.commands import (CommandSystemDonate, CommandUIRender)

import pandas as pd
import zipfile

def process(participant_id: str):
    platform = "Twitter"
    progressbar_percentage = 50

    # Start of the data donation flow
    while True:
        # Create the prompt file page (ask the participant to submit a file)
        # Render the page (Show the page)
        file_prompt = generate_file_prompt(platform)
        file_prompt_result = yield render_page(platform, file_prompt, progressbar_percentage)

        # If the participant did submit a file
        if file_prompt_result.__type__ == 'PayloadString':

            # Validate the file the participant submitted
            # You want to know whether the participant submitted something you can work with
            # In general this is wise to do 
            is_data_valid = validate_the_participants_input(file_prompt_result.value)

            # Happy flow: The file the participant submitted is valid
            if is_data_valid == True:
                progressbar_percentage += 50

                # Extract the data you are interested in
                # Generate a consent page (The participant can review the data they are about to donate)
                # Render the page
                extracted_data = extract_the_data_you_are_interested_in(file_prompt_result.value)
                consent_prompt = generate_consent_prompt(extracted_data)
                consent_prompt_result = yield render_page(platform, consent_prompt, progressbar_percentage)

                # If the participant clicked yes donate: then donate
                if consent_prompt_result.__type__ == "PayloadJSON":
                    yield donate(f"{participant_id}-{platform}", consent_prompt_result.value)

                break

            # The validation check did not pass, ask the participant to retry a file submission
            if is_data_valid == False:
                retry_prompt = generate_retry_prompt(platform)
                retry_prompt_result = yield render_page(platform, retry_prompt, progressbar_percentage)

                # The participant wants to retry: start from the beginning
                if retry_prompt_result.__type__ == 'PayloadTrue':
                    continue
                # The participant does not want to retry or pressed skip
                else:
                    break

        # The participant did not submit a file (the participant pressed skip)
        else:
            break

    # The participant reached the end of the donation flow
    # Render a thank you page
    yield render_end_page()
```

**The functions used in `process`**

These are all the functions used in `process` together they make up `script.py`.

<details>
<summary>extract_the_data_you_are_interested_in</summary>

```python
def extract_the_data_you_are_interested_in(zip_file: str) -> pd.DataFrame:
    """
    This function extracts the data the researcher is interested in

    In this case we extract from the zipfile:
    * The filesnames
    * The compressed file size
    * The file size

    You could extract anything here
    """
    names = []
    out = pd.DataFrame()

    try:
        file = zipfile.ZipFile(zip_file)
        data = []
        for name in file.namelist():
            names.append(name)
            info = file.getinfo(name)
            data.append((name, info.compress_size, info.file_size))

        out = pd.DataFrame(data, columns=["File name", "Compressed file size", "File size"])

    except Exception as e:
        print(f"Something went wrong: {e}")

    return out
```

</details>

<details>
<summary>validate_the_participants_input</summary>

```python
def validate_the_participants_input(zip_file: str) -> bool:
    """
    Check if the participant actually submitted a zipfile
    Returns True if participant submitted a zipfile, otherwise False

    In reality you need to do a lot more validation.
    Some things you could check:
    - Check if the the file(s) are the correct format (json, html, binary, etc.)
    - If the files are in the correct language
    """

    try:
        with zipfile.ZipFile(zip_file) as zf:
            return True
    except zipfile.BadZipFile:
        return False
```

</details>

<details>
<summary>render_end_page</summary>

```python
def render_end_page():
    """
    Renders a thank you page
    """
    page = props.PropsUIPageEnd()
    return CommandUIRender(page)

```

</details>

<details>
<summary>render_page</summary>

```python
def render_page(platform: str, body, progress: int):
    """
    Renders the UI components
    """
    header = props.PropsUIHeader(props.Translatable({"en": platform, "nl": platform }))
    footer = props.PropsUIFooter(progress)
    page = props.PropsUIPageDonation(platform, header, body, footer)
    return CommandUIRender(page)
```

</details>

<details>
<summary>generate_retry_prompt</summary>

```python
def generate_retry_prompt(platform: str) -> props.PropsUIPromptConfirm:
    """
    Generates a retry screen, this can be used if validation failed for example.
    You can aks the participant to try again, and go back to the submit file prompt
    """
    text = props.Translatable({
        "en": f"Unfortunately, we cannot process your {platform} file. Continue, if you are sure that you selected the right file. Try again to select a different file.",
        "nl": f"Helaas, kunnen we uw {platform} bestand niet verwerken. Weet u zeker dat u het juiste bestand heeft gekozen? Ga dan verder. Probeer opnieuw als u een ander bestand wilt kiezen."
    })
    ok = props.Translatable({
        "en": "Try again",
        "nl": "Probeer opnieuw"
    })
    cancel = props.Translatable({
        "en": "Continue",
        "nl": "Verder"
    })
    return props.PropsUIPromptConfirm(text, ok, cancel)
```

</details>


<details>
<summary>generate_file_prompt</summary>

```python
def generate_file_prompt(platform: str) -> props.PropsUIPromptFileInput:
    """
    Generates a prompt that asks the participant to input a file
    """
    description = props.Translatable({
        "en": f"Please follow the download instructions and choose the file that you stored on your device. Click “Skip” at the right bottom, if you do not have a {platform} file. ",
        "nl": f"Volg de download instructies en kies het bestand dat u opgeslagen heeft op uw apparaat. Als u geen {platform} bestand heeft klik dan op “Overslaan” rechts onder."
    })
 
    return props.PropsUIPromptFileInput(description, "application/zip, text/plain")
```

</details>

<details>
<summary>generate_consent_prompt</summary>

```python
def generate_consent_prompt(df: pd.DataFrame) -> props.PropsUIPromptConsentForm:
    """
    Generetas a prompt screen with table(s) with the extract data for the participant to review
    """
    table_title = props.Translatable({
        "en": "Zip file contents",
        "nl": "Inhoud zip bestand"
    })
    table = props.PropsUIPromptConsentFormTable("zip_contents", table_title, df)
    return props.PropsUIPromptConsentForm([table], [])
```

</details>

<details>
<summary>donate</summary>

```python
def donate(key, json_string):
    """
    Sends data to the backend
    """
    return CommandSystemDonate(key, json_string)
```

</details>



### Start writing your own `script.py` using the Port api

Now that you have seen a full example, you can start to try and create your own studies. With the elements from the example you can already build some pretty intricate data donation flows.
Start creating your own by `script.py` by adapting this example to your own needs, for example, instead of file names you could extract data you would actually like to extract yourself.

If you want to see which up what UI elements are available to you checkout `api/props.py`. In general you need to construct your own pages (prompts) and render them with `render_page` (dont forget `yield`).

### The usage of `yield` in `script.py`

Did you notice `yield` instead of return? `yield` makes sure that whenever the code resumes after a page render it starts where it left off.
If you render a page you need to use yield instead of return, just like in the example.

### Try the donation flow from the perspective of the participant

If you want to try out the above example, follow the installation instructions and start the server with `npm run watch`.

### Tips when writing your own `script.py`

**Split the extraction logic from the data donation flow logic**
You can define your own modules where you create your data extraction, you can `import` those modules in `script.py`

**Develop in separate script**
You are better off engineering your extraction logic in different scripts and put them in `script.py` whenever you are finished and only need to do small tweaks

**Develop your own modules**
You can define your own modules use them to organize your code and make it reusable

**Check the browser console**
In case of errors they will show up in the browser console. You can write data to standard out in Python and it will show up in the browser console (for example with `print`).

**Keep the diverse nature of DDPs into account**
At least check a couple of DDPs to make sure its reflective of the population you are interesed in. Thinks you can check are: data formats (html, json, plain text, csv, etc.), language settings (they somethines lead to json keys being in a different language or file names other than English).

**Don't let your code crash**
You cannot have your script crash, if your Python script crashes the flow stops as well. This is not a good experience for your participant.
For example in the code you do the following: `value_i_want_to_extract = extracted_data_in_a_dictionary["interesting key"]` if the key `"interesting key"` does not exists, because it does not occur in the data of the participant, the script crashes and the participant cannot continue the data donation flow.

## Limits of Port

Currently Port has the following limitations:

* Port is just a frontend, you need to package this together with a server and deploy it with a data storage solution that securely stores the donated data. This can be quite the task, checkout the solutions that are already out there.
* Port is running in the browser of the participant that brings in limitations, such as constraints on the files participant can submit. The limits are around 2GiB thats what Pyodide can handle. But less is better. So keep that in mind whenever you, for example, want to collect data from YouTube: your participants should exclude their own personal videos from their DDP (including these would result in a huge number of separate DDPs of around 2GiB).
* Port currently works with text data, nothing keeps us from using other formats in the future (but the constraints on file sizes are still there)
* Port should run fine on mobile, however its not optimized for it yet, you might need to do some tweaking yourself
* The tables in Port have a search feature which can be slow when table sizes go over a certain number of records (5000-10000) with the number columns also being a factor. In case you expect huge tables from your participant, you should split up the tables into smaller tables and present those.
* Some texts are (still) hard coded and need to be changed in the Typescript code. If you find yourself unable to change some texts you would like to change, search through the source code for the text you want to change and change the Typescript files (with `.tsx` extension)
