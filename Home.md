Welcome to the Blood Analysis wiki! 

_Are my hemoglobin levels too low?_

_Given a 10% safety margin from the minimum recommended value, do my hemoglobin levels fall within this range or less?_ 

It's the same question. The first is a common user/business question. The second is the technical question.

Likewise, I will reframe the **leading question** and then break it down into its technical questions, requirements, steps.




### What are my low and high blood values? 
* Define a "safety margin" applied to the ends of the recommended range. Example: 10% safety margin means that if the blood value is 10% close or less to the recommended minimum, or 10% close or more than the recommended maximum, it is classified as "low" or "high" 
  
### I see my blood values, but by how much are they distant from the recommended values?
* Calculate percentages from the minimum value, i.e. my platelets are 8% lower than minimum (-8%), 34% higher than maximum (+134%). 
* In which quantile is blood value?
* Do you need to scale all values? For example from scale 40-70 to 0-100
* Create a scaled dataframe of the original values. This dataframe contains all the values, but scaled on a scale 0-100, for immediate interpretability. Or 0-1 scale?
* Create a scaling algorithm that allows you to scale back and forth values from one scale to another 

### If I compare my values with another scale, wil I have the same results?
* Do different associations worldwide use different scales? Can the scale differ on a country level? 
* Is it possible to gather all most known scales, calculate the average for each scale, and recompute values based on this new "average" scale? 

### Is there anything in my blood, any pattern?
* Compute the correlation between all blood values with each other
* Define how you define that there's a pattern, for example Pearson corr > |0.7| 
* Plot only the most relevant patterns? Or all combinations of blood values?

### Is there something else I need to take into consideration to read these values correctly?
* What factors need to be taken into consideration that affect the way you interpret values?
* Can sex, age influence the way you interpret values? For example, based on factor X we can say that value Y is normal, but are there ways in which as factors change, the interpretion, the meaning of the values change? What is normal through a factor, might be anormal through different factor

### Are my values normal?
* To define normal, what is the tolerance level in which we consider that a blood is 'normal'? 
* Based on what, and by how much, do we assess that some value is normal or not?
