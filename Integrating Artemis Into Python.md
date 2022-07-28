# Python Code Documentation

## Setup and Installation
Run the following commands in your terminal to install our Python module using pip
```sh
python -m pip install artemis_labs
python -m pip install artemis_labs --upgrade
```

## Integrating Artemis Into Your Python Codebase
### ✏️ Step 1: Import Artemis Python module
Import the artemis code module using the following import statement
```python
from artemis_labs import artemis
```


### ✏️ Step 2: Launch GUI
Run the following command at the top of your code to launch the Artemis GUI
```python
app = artemis()
```

### ✏️ Step 3: Set event listeners
To create an event listener on an component, write the code below, replacing `Event Type` with the chosen event type from the table below, the `Component Name` with the name you gave the GUI component in the visual designer, and the function you'd like to have called when the event occurs.
```python
app.on("Event Type", "Component Name", callback_function)
```

Example of setting callback on a button
```python
# Function which is called when the button 'run' is clicked
# This function extracts the state of the components named inputEmail
# and inputPwd, and it prints their values
@param state JSON object containing GUI state (passed by callback handler)
def printLoginInfo(state):
   email = state['inputEmail']
   pwd = state['inputPwd']

# Create callback which executes function runMyCode after component named 'run' 
# is clicked
app.on('click', 'run', runMyCode)
```

The following `Event Type` are supported at the moment by Artemis:
| `Event Type`      | `Event Description `|
| :---        |    :----:   |
| Click      | Button click       |



<hr/>

### ✏️ Step 4: Updating components
To update the content of a component, write the code below, replacing `Component Name` with the name you gave the GUI component in the visual designer, and `ComponentValue` with the content you'd like to update the element with (see below for acceptable values):
```python
app.update('Component Name', 'Component Value')
```


Example of updating component of type Text:
```python
# Update component named 'MyHeading" with text "New Title"
app.update('MyHeading', 'New Text')
```

Example of updating component of type Image / GIF:
```python
# Update component named MyPlot with image at path ./exportedMatPlotLibPlot.png
app.update('MyPlot', artemis.load_image('./exportedMatPlotLibPlot.png'))
```

The following `Component Value` are supported at the moment by Artemis:
| `Component Type`      | `Component Value Format `|
| :---        |    :----:   |
| Text / Numeric      | "value" |
| Image / GIF | artemis.load_image('image_path') |

<br>

# Python Code Example

## ✏️ Step 1: Building GUI
We navigate to the [Artemis visual design tool](https://artemisardesigner.com/login.html), and we use our drag and drop components to build the application below. We then download this design `app.json` by clicking the "Export" button at the top. We then place this next to our Python script.
![GUI Outline](/Readme/images/walkthrough_p1.png)

## ✏️ Step 2: Integrating Into Codebase

**Step 1**: Import Artemis with the code:
```python
from artemis_labs import artemis
```

**Step 2**: Set a `click` event listener on the GUI button named 'run' which calls the function `runVisualizer` when triggered
```python
app.on('click', 'run', runMyCode)
```

**Step 3**: Define the callback function `runVisualizer` which takes in the GUI state with the param `state`:
```python
def runVisualizer(state):
   ...
```

**Step 4**: Inside runVisualizer, extract the value of the three GUI inputs fields (`input-mean`, `input-std` and `input-samples`) by looking up their respective names in the JSON `state` object 
```python
def runVisualizer(state):

   # Unpack state
   mean = float(state['input-mean'])
   variance = float(state['input-std'])
   samples = int(state['input-samples'])
   ```

 **Step 5**: Call the function `generate_animated_normal` with these arguments to generate a GIF displaying an animated histogram
 ```python
 # Generate animated normal
 gif_path = generate_animated_normal(mean, variance, samples)
 ```

**Step 6**: Update the image in the gui named `pdf` with this GIF by calling the code:
```python
app.update('pdf', artemis.load_image(gif_path))
```

 **Step 7**: Update the header in the gui named 'header' with the text 'My Plot' by calling the code:
```python
app.update('header', 'MyPlot')
```

Putting this together, we have the following script:

![GUI Outline](/Readme/images/walkthrough_p2.png)

## ✏️ Step 3: Launching the code
Now, we run the code from the terminal by typing:
```ssh
python code.py
```

And we observe a web browser appear running our GUI. We enter in some values, press run, and observe the code run as expected.

![GUI Result](/Readme/images/walkthrough_p3.gif)


# Troubleshooting

### Pip Installation is Failing
If you are using `pip install` or `pip3 install`, problems may sometimes occur. Instead use the following commands:
```sh
python -m pip install artemis_labs
python -m pip install artemis_labs --upgrade
```
### Python module not allowing me to use the latest features
Ensure your Python module is upgraded by entering into the terminal:
```sh
python -m pip install artemis_labs --upgrade
```
### Visual interface not updating
Please export the latest version of your website from the Artemis designer, place it next to your Python script, and ensure it is labeled exaclty `app.json`.

### Element callback not working
Please ensure that your Python code is setting a callback on the correct element name. Note that element names are **case-sensitive** and **must be unique**. If you capitalize your element name incorrectly, spell it incorrectly, or have two instances of your element name, issues may arise.
