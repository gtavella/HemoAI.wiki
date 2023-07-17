**Logic and flow of the program.**

create a class Blood
this class exposes methods for validating data, analyzing blood, finding patterns, scaling values
when I have a value, I can switch 
the class BloodComponent is a child of Blood
you cannot make changes to blood values
you have two dataframes: original and scaled 
you work with the scaled one. 0-1 scale. 
if you want the original dataframe you need to ask for it


class Blood:
  initialize by validating and formatting the dataset, expose any problem before any analysis
    what is necessary in order to do analysis? how should the data by validated, cleaned, formatted?

  interpret these values with this reference scale (that is, the framework in which to frame that values are normal, low, high etc.)



every component has 
class BloodComponent:
  scale -> default scales to 0-1
  scale_original -> scales from 0-1 to original scale



