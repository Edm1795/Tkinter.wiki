############## Helpful for Navigating ##############

# alt 2 --> opens book marks, shift F11, opens floating window.
# alt 7 --> structure of code
# See all latest changes, right click, local history --> show history ( near bottom of menu)
# ctrl + Shift + E = recently changed code

########## Commit ##############
# select commit at top right (green arrow)
# Select name of file to commit
# Write in comments
# press commit and push
# press push

############# Adding New Functions as Buttons to Interface #############

### Example adding a button which takes an argument
#deleteItemButton = Button(top, command=lambda: self.deleteItem(itemName), text="Delete Item", width=12)
# Remember to also grid button


############## Key Values for Program ##############

############## Label's showing name of items ##############
#  self.labelWidth -------- inside itemNameFormatter()

##############   Canvas holding all speedometers ##############
#  canvasWidth ----  inside itemNameFormatter()
#  cavasHeight ------ inside itemNameFormatter()

# self.speedometerDict ----- The dict which holds the values of each item in stock, {itemNameAsKey: Value as list of lists [[values for drawCircle() label row and col...],[values for updateSpeedometer() circle row and col...],amount of stock]}
# self.stockAndUnitValueDict = {'Blue Pens': [3,86]} # dictionary with list of 2 values [number of items constituting max stock (appears actually to be current amount of stock, not the max), unit of speed for each item] Eg: 3 items = max stock, each item takes 86 km/h of speed
## update quantity in Speedometer diCt  takes the updated quantity, not the max.  calcSpeed() also uses the stockAndUnitValueDict[0]

######## Appearance ###########

### Labels showing name of item ###
# self.labels.append(Label(self.frame2, width=self.labelWidth, text=itemNameFormatter(itemName), bg="#121212", fg="white")) fg is text colour


## Speedometers ##
# c = Canvas(self.frame2, width=canvasWidth, height=cavasHeight, bg='white')  # Create canvas for speedometer (right side holding actual speeds)

### Pop Up Windows
# Add Item pop up         top = Toplevel(self.master)  # add bg="#373738" for colour



# Version 0.1
# 1. This is the first point where this project takes real formation. It opens a main window and displays speedometers showing the amount of
#     quantity in stock.  The speedometer itself works although has not been scaled yet to show mulitple items independently

# Version 0.2
# 2. Changed speedometerList to a dict. speedometerDict. This will make updates to stock items easier as the item
#       can be accessed by its key.

# Version 0.25
# 3.  Added list into speedometerDict which calls the updateSpeedometer method

# Version 0.3
# 4.  Adds pickle function to update config file
# 5.  Adds pickle function to load config file into speedometerDict
# 6. Improves addItem to receive name of item from user, update config file, and reload the screen to show new item
# 7. Sets w width to the Label widgets of 8 characters, this standardizes the size of all labels. Will need to create a new function to add new
#       lines to text inside the label widgets.
# 8. Adds button for updating speedometers

# Version 0.4
# 9. Adds "add item" button which opens a popup window, takes the name entered, updates the speedometer Dictionary and updates the config file

# Version 0.5
# 10. Add item function now automatically calualates the grid position to place the new item on the screen.
#           note: it only works on one row, and is not sophisticated.

# Version 0.6
# 11. Draw sped circles and speeds seperately.  Currently the drawcircles() can draw all speds but then updating the speed itself is only working on the last sped. probably
#            because drawcircles can only access the last canvas created.  Confirm the cause of the problem, then if correct make a list for all canvases.
#  12. Created self.canvases = [] and self.labels = [] to hold all such objects
#  13. drawCircles() now draws all the speedometers first, then updates the speedometers to their correct speeds one by one (quantities)

#  This is a key improvement for scaling up the interface

# Version 0.7
#  14. Adds itemNameFormatter(itemName) which formats the names of stock items so that they fit into their labels nicely (this was a lot of work)

# Version 0.8
#  15.  Put colour changing loop inside updateSpedometer()
#  16.  improved row configurations to fill screen properly:
#
#          self.master.grid_columnconfigure(0, weight=1) # Allows frames to expand as master window expands; weight tells how much of the columns it takes
#         self.master.grid_columnconfigure(1, weight=3) #  weight gives 3 times as much column as the other columns
#         # self.master.grid_columnconfigure(2, weight=1)
#         self.master.grid_rowconfigure(1, weight=1)  # rowconfigure states: first row takes 1 parts of space

#  Version 0.9
#  17.  Added numerical speeds to speedometers:
#           self.canvases[-1].create_text(18, 75, text="0", fill="black", font=('Helvetica 10'))  # draw "0" to left bottom of speedometer
#           self.canvases[-1].create_text(87, 75, text="100", fill="black", font=('Helvetica 10'))  # draw "100" to right bottom of speedometer

# Version 0.91
# 18. attempting to add buttons to each canvas holding the spedometer, so that values of the item can be changed--inside draw circle method
# so far so good, create canvas, create button on canvas, then append canvas.

# Version 0.92
# Edit button opens a new window,a nd receives input but doe snot correctly update the Speedometer Dict.

#  18.  Made screen responsive to speedometers, it places them into rows and cols based on size of screen and size of boxes

#             for k, val in self.speedometerDict.items():  # {itemNameAsKey: Value as list of lists [[values for drawCircle() label row and col...],[values for updateSpeedometer() circle row and col...]]}
#                 if col < maxNumOfBoxes:  # Below the maximum of allowed boxes
#                     self.drawCircle(k, [row, col], [row,
#                                                     col + 1])  # {'Blue Pens':[[1,1],[1,2],501],...} Note, only sends first two lists, not the final value 501.  Eg: [0,0],[0,1]... [0,2],[0,3]...[0,4],[0,5]
#                     col += 2  # Increment by 2 so as not to overlap with previous boxes
#                 else:  # Above the maximum of allowed boxes, sets values for drawing on the next row on the screen and draws circles and labels for the first item of that row
#                     col = 0
#                     row += 1
#                     self.drawCircle(k, [row, col], [row,
#                                                     col + 1])  # {'Blue Pens':[[1,1],[1,2],501],...} Note, only sends first two lists, not the final value 501
#                     col += 2  # Increment by 2 so as not to overlap with previous boxes

# Ver 0.93
# Program now can accept editing of stock quantities by way of the edit button. Key problem was associating the edit buttons to their correct items
# this was solved by sending the itemName to the editItem function as part of the buttons' commands using lambda so that the command would not be
# immediately run.

#  19. Next, get proper calculation of box widget size.  Need to instantiate one label w/o posting it and then get its pixel width
#  20. removed extraneous entry widgets; adjusted size of buttons, attempted to make a clearFrame() which is not working properly
#  21.  Added grid_propogate(0) to frame 1 and 2 to fix size of frames while inputting widgets (Jen's great discovery).
# 22. Improved much of the documentation
# 24. Changed some values on how the speeds are drawn in the circle: 1. now it increments through its loop in units of 1, rather than 2 which makes for a smoother
# turn of the circle. 2. This also lets even numbers be used for the max stock (now 578= max). 3. This makes setting up the stock divisions simpler mathematically.

# Ver. 0.94
# 25. added Def calcSpeed() which calculates the correct speed relative to what is full stock.  Eg: if 3 boxes = full stock, it will output 578 km/h (shown as 100 on
# the interface).

# Ver. 0.95
# 26. added update to stockAndUnitvalueDict
# 27. moved the:
#             setMaxStockEntry.delete(0, END)  # Delete text in entry field
#             addItemEntry.delete(0,END)  # Delete text in entry field. (Note, This deletes the value inside the Entry itself not merely clearing the screen.)
# to be together inside the addMaxStockValue() function so both are deleted at the same spot and also so that the Entry field contents is still usable when needed
# for populating the dictionary StockandUnitValue.

# Ver 0.96 (start considering actual program flow from the very beginning of a user building inventory
# 28. Empty the speedometerDict (which holds all key values of items) and build it sequentially from the user interface.
# 29. added clearSpeedoframes() to drawCircles() method in order to fix drawing of speeds. originally if you pressed update speds more than once, it would not properly
# draw those speeds but would leave them all white.
# 30. Delete speedomterdict contents
# 31. fix index error when adding first item to updateSpeedometerDict.
# 32. Round values of stock to whole numbers then insert them into the speedometerdict (key fix)

# Ver 0.97
# 33. Improve the config file: upon opening the program, load speedometerDict and StockAndUnitValueDict to the program

# Ver 0.98
# 34. VERY Important fix: The program now saves data and loads data correctly.
#     The problem was that the updateConfigFile() was being run before the dict itself was being updated thus the config file was receiving an empty dict.
#     This was resolved by moving the updateConfigFile() to the addMaxStockValue (line 293).
# 35. Next Item: Add config update to each individual 'edit' button which edits the stock quantity.
#     Added self.updateConfigFile() to updateQuantityInSpeedometerDict()
# 36. deleting function added to edit button for each speedometer

# Ver 0.99
# 37. Added assert to check addItem quanities are always integers. Interesting note: you do not need to use while loops
#     to make loops in tkinter, it simply automatically loops for you. The assert is inside a try block inside the addItemToSpeedometer() sub
#     function. The assert must be here so as to catch potential user errors before anything is added to the dictionary
# 38. Added display of Max Stock to edit item popup window. While doing this I found an odd problem with the stockAndUnit... where
# the max stock value was actually the current value of stock. THis is fixed, the dict now has 3 values {key,[0,0,0]} [Max,Unit speed,current stock]
# editItem() now has display for max stock in the item text option
# editItemLabelTitle = Label(top, text=itemName + '     ' + '(Max Stock = ' + str(self.stockAndUnitValueDict[itemName][0]) + ')', font=('Cambria 14'))
# calcSpeed() now calcs the speed by index 2 [2] the proper spot for current stock:
# speedOfItem = (self.stockAndUnitValueDict[k][2] * self.stockAndUnitValueDict[k][1]) + 320  # multiples the number of stock by unit of speed then adds 320 (320 is actually the strating value for no stock or speed of 0 km/h)
