Very often you will receive multiple spreadsheets of the same number of columns that need to be combined into one. You can use many tools to accomplish this including the command line.

However, this script allows you to store all of the data in one Pandas data frame with the filenames the data came from as an additional column. If you need to do any normalization or data munging it can be performed on this master data frame instead of excel.

Please note I found this script on stack overflow and have found it immensely useful.

The link to the post is [here](https://stackoverflow.com/questions/42756696/read-multiple-csv-files-and-add-filename-as-new-column-in-pandas) .

To use the script update the below function  :

`glob.glob('master_folder/*.csv')`  

Change the file location from master_folder to where the files are located. If the extension of your file is different than a csv replace .csv with the file extension. Note that this will only work on simple formats like .txt or .csv and will not work on .xls, those will need to be converted or you will need to modify the function pd.read_csv to pd.read_excel

