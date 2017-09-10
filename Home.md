Welcome to the python-shifu wiki!

# Problem List
To record the problem comes to mind, and how I solve it.


## 1, How to change config file        
In Shifu, the config file is generated as ModelConfig and ColumnConfig, and the user could edit it to training model, while in python command line, it hard to image, ask user switch to folder version to edit the file, then continue running next step.             

Solutions: We should be consistent the user experience use shifu with use scikit-learn. And these configs should be as parameters in python module.            

## 2, Design user interface for python module.                
Details see: [design document](https://github.com/wuhaifengdhu/python-shifu/wiki/Design-Document)