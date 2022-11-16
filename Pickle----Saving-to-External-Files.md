# Using Pickle

## rb mode ## 
The first example will open the file in rb mode (reading only). If the file name does not exist it will throw a FileNotFoundError. If you read from a file which is empty (p.load(f)) it will throw a EOFError. You need to make sure the file has content or else handle the error.


Example 1.
```        
with open('config.txt', 'rb') as f: # rb mode only reads files which must already exist in the directory
            try:
                self.speedometerDict=p.load(f)
            except:
                self.speedometerDict={}
            print('The speedometer dictionary has been loaded from the config file')
```

wb mode -- WB mode will write to a file and will also create the file if it does not exist.

Example 2.
```
with open('config.txt', 'wb') as f: # wb mode can write to a file and will create the file if non pre-exists
            try:
                self.speedometerDict=p.load(f)
            except:
                self.speedometerDict={}
            print('The speedometer dictionary has been loaded from the config file')
```

Reading: You can not run a read function (p.load) in write mode, wb. This will throw a Unsupported function error of Read.

Example 3.
```
with open('testFile2.txt', 'wb') as f2:  # wb mode can write to a file and will create the file if non pre-exists
   dict = p.load(f2)
   print('testFile2 loaded')
```


Example 4
```
with open('testFile.txt', 'rb') as f:
    if len(cardsDict) != 0:
        cardsDict = p.load(f)
    else:
        print('the dictionary is empty')
```