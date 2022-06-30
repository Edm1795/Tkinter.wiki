Webpage: https://stackoverflow.com/questions/11980812/how-do-you-create-a-button-on-a-tkinter-canvas

Use the create_window function to make a window which is given coordinates and then holds the button inside of itself:
`       # Create canvas object and label object and place them into their respective lists

        c = Canvas(self.frame2, width=canvasWidth, height=cavasHeight, bg='white')  # Create canvas for speedometer
        c.create_oval(self.circProp[0], self.circProp[1],self.circProp[2],self.circProp[3],width=self.circProp[4])
        c.create_text(18, 75, text="0", fill="black",font=('Helvetica 10'))  # draw "0" to left bottom of speedometer
        c.create_text(87, 75, text="100", fill="black",font=('Helvetica 10'))  # draw "100" to right bottom of speedometer


        #### Main Code Here -->  create and place edit button for editing values of the stock item
        editButton = Button(c, text='Edit')                       # create button on the canvas
        c.create_window(110, 10, anchor=NW, window=editButton)    # Create a window on the canvas to hold to hold the button with coordinates 110, 10

        # Grid the canvas, append the canvas to list
        c.grid(row=cirRowCol[0], column=cirRowCol[1], sticky='nse')
        self.canvases.append(c)  # append the canvas to list`