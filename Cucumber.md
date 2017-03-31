# Cucumber explanations

To check on how to write feature files for Cucumber testing, please go to [Cucumber page](https://github.com/cucumber/cucumber/wiki/Feature-Introduction)

To check on how to write step files for Cucumber testing, go [here](https://cucumber.io/docs/reference/jvm#java) 

## Some tips
If the page is not clear enough about how to write feature files:

### Datatables
When specifying a scenario, you can load a list with data using: "Given a list of element:", and specify data as:
```
| header1 | header2 | header 3 |
| data1 | data2 | data 3
```

Once you create a feature file, IntelliJ will ask you to create the steps class. Implement all the methods and you may have to:
 - Add a List of elements as a parameter to the method even if you specified one for the feature test (i.e. Given a list of....)

# Project structure
 - Step files will be in src/test/java/cucumber/steps as it should be. 
 - Feature files will be in src/test/resources/features

# Plugin for Intellij
In Intellij you can go to File > Settings > Plugins > Install Jetbrains plugin... and you can find it there