r-mode will throw File Not Found Errors if the file does not exist.

w-mode will delete all previous content on a file when it opens, leaving only the newest saved data.
    w-mode appears to write the contents as a list however which is not good if you do not want a list.

```
dict1={'key':2}


with open('testFile3.txt', 'w') as f2:  # open to write and then write data; w-mode will clear all previous content before writing to the file
   f2.writelines(dict1)
   print('testFile2 loaded')
   f2.close()

with open('testFile3.txt', 'r') as f2: # open as read and then read; if no data is present it will not throw an error.
   contents = f2.readlines()
   print('testFile2 read',dict1.items())
   f2.close()
```