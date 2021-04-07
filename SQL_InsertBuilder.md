A common scenario you may encounter is that you are given a list of ids and asked to pull information about said IDs from your SQL environment. Sometimes you can replicate the dataset with a query but many other times there is no comprehensive way to do this.

If there are a handful of ids included in the file then you can insert those into a where clause but when you have over 1,000 unique ids SQL starts throwing errors.

This script takes the list of ids and creates insert statements that are 990 inserts long to create easier-to-read SQL.

The script makes the following assumptions about your data:
1.All of the ids you want to capture are in the first column
2.You are inserting strings into a table
3.The file is a csv format. You can modify the delimiter to be something other than a comma by editing the second variable in the pd.read_csv function.   

`
target_file = pd.read_csv(target_file_location, ",")`  

There are three variables you can modify on lines 5-7:

***
`
insert_string = "insert into  #temp values "  `  
`target_file_location = "target1.csv"  `  
`output_file_location= "ouput.csv" `

The _insert string_ is the name of the table you are going to be inserting the values into for your query  
The  _target_file_location_ is the location of the file containing all of the ids  
The  _output_file_location_ is the location of the file where you want your output

   

