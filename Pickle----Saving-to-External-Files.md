```        
with open('config.txt', 'rb') as f:
            try:
                self.speedometerDict=p.load(f)
            except:
                self.speedometerDict={}
            print('The speedometer dictionary has been loaded from the config file')
```