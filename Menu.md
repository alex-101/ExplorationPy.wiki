# Menu
`API.menu()`

`menu` lets the user choose an item from a list. The user will be provided with a list with each item corresponding to an index, they will then enter the index of the item they wish to select, if they input an invalid index, they will be asked again until they input a correct one.

### Example Usage
```python
Chosen = API.menu(["Let him go.", "Search Him."])
if Chosen=="Search Him.":
    API.write("You found the device, arrest him.",0.05) # Prints gradually.
else:
    print("You lost the suspect! That was him.")
```

### Parameters
| Name  | Type | Description |
| ------------- | ------------- | ------------- |
| options | list | The options available to the user. |

### Returns
| Type | Summary |
| ------------- | ------------- |
| String | The string that the user selected. |