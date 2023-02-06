# taken from: https://stackoverflow.com/questions/64768464/how-to-smooth-the-edges-around-an-oval-in-tkinter/64773958#64773958

import tkinter as tk

root = tk.Tk()

c = tk.Canvas(root)
c.pack(fill='both', expand=True, anchor='nw')


def poly_oval(x, y, width, height, resolution=32):
    points = [x, y,
              x + width, y,
              x + width, y + height,
              x, y + height,
              x, y]

    return c.create_polygon(points, fill='#f00', smooth=True, splinesteps=resolution)


def poly_roundrect(x, y, width, height, radius, resolution=32):
    # this is not a true round rect
    # it's a round rect with the potential to have invisible garbage that cheats
    # it cheats convincingly if you don't use an outline when it is cheating
    radius = min(min(width, height), radius * 2)
    points = [x, y,
              x + radius, y,
              x + (width - radius), y,
              x + width, y,
              x + width, y + radius,
              x + width, y + (height - radius),
              x + width, y + height,
              x + (width - radius), y + height,
              x + radius, y + height,
              x, y + height,
              x, y + (height - radius),
              x, y + radius,
              x, y]

    rect = c.create_polygon(points, fill='#1f1', smooth=True, splinesteps=resolution)

    # display vertices
    # for i in range(0, len(points), 2):
    #    poly_oval(points[i]-2, points[i+1]-2, 4, 4)

    return rect


rect = poly_roundrect(10, 10, 300, 50, 10, 64)

root.mainloop()