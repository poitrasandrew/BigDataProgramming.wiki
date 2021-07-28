#### Name: Andrew Poitras
#### Email: ap3h7@mail.umkc.edu

<br/>
 
Write brief explanation here:
First I used _**hdfs dfs -put**_ to put both files into the hadoop folder.

Then I used _**hdfs dfs -appendToFile**_ with both files to append each of them to an empty file.

I checked HUE to ensure that the files appended successfully.

Then I used _**hdfs dfs -cat**_ with _**head -5**_ to view the first five line of the new file and used _**-appendToFile**_ to append it to the end.

Then I used _**hdfs dfs -cat**_ with _**tail -5**_ and _**-appendToFile**_ to append the last five lines of the word_list.txt file to the new file

Last, I used HUE to look through the new file to check that all of the correct words were appended to the file.