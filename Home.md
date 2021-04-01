Welcome to the ExplorationPy wiki!

This wiki mainly documents ExplorationPy's API.

# Introduction.
The ExplorationPy API allows you to develop your own "Missions" to be installed and ran by players.
To make a new mission, create a python file inside `ExplorationPy/Missions`.
It is recommended you start it like this:
```python
#// File Name: Example.py
#// Mission Name: Example
#// Description: Play this example world.
#// Credits: Alex
```
Then, create the following variables inside the global environment.
```python
ExplorationPyFile = 1
Name = "The Void"
AuthorS = "Alex"
Description = "Voyager slips into a pocket of subspace where many other ships are trapped and must steal from each other to survive. Only with the help of other star ships can they all escape the void. You will play the captain."
``` 
Set `ExplorationPyFile` to the version you want the mission to run in.
Any syntax errors will stop the Mission from being imported to the `Main` window, instead "fatal 003" is thrown.
If a python file without the value `ExplorationPyFile` exists inside `ExporationPy/Missions` then an error will be thrown.

After you've created the globals and optional comment, it's usually a good idea to import any needed modules like this.
```python
global time
try:
    import time
except Exception as Exc:
    print("ERROR 006 ('README.txt')")
    input()
    exit()
```
I encourage the usage of such exceptions as ExplorationPy is designed to be user friendly, I'm aware you could narrow `Exception` down to `ModuleNotFoundError`, but 006 reads "Error whilst loading a module.". All exceptions would fit into this.

You should then define `Game` as a function with the parameter "API". Here's an example.
```python
def Game(API):
    print("Thanks for playing my mission!")
```
`Game` is passed a library of functions and values. You can view them on this wiki's pages.

Thank you for putting up with my terrible terminology! Enjoy ExplorationPy.
