Default denial reporting in various EMRs often leaves something to be desired. To find patterns you need normalized data but often denials are not presented in this way. One account may show  M50,A1,B10 while another account may show A1,M50,B10. Intellectually these are the same denial but if you try to build a query or use a pivot table you won't see the pattern.

The clean denials function normalizes these patterns to be alphabetical to ensure consistency.

Additionally, you can populate the list _subset_list_ with specific denial codes that you want to see and if you uncomment line 10 and comment line 9 the function will normalize only the codes you selected.

As an example assume you have a dataframe  data_foo in pandas with two columns Claim_ID and Denial_List.

To use the code you would run the following command
`data_foo['normalized_denial]'=data_foo['Denial_List].apply(clean_denials)`

The output will always be returned as a _ delimited list.

Note depending on how your EMR returns lists of denials you will need to modify the variable _denial_delimeter_
