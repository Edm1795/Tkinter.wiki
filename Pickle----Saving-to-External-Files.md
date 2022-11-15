Using Pickle

rb mode -- The first example will open the file in rb mode (reading only). If the file name does not exist it will throw an error.

Example 1.
```        
with open('config.txt', 'rb') as f:
            try:
                self.speedometerDict=p.load(f)
            except:
                self.speedometerDict={}
            print('The speedometer dictionary has been loaded from the config file')
```