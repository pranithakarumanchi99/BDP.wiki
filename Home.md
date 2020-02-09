# Welcome To ICP 1

Downloaded the cloudera operating system  from the link.
 
Downloaded the oracle virtual box

Extracted the cloudera files to a directory

Installed Oracle  VM2.

Created a Virtual Machines.

Go to file and selected  import Appliance to select the VM image from your hard drive.

Create a file named  as localfile and then  followed these commands

1)creating directory in hdfs cloudera

$ hadoop fs -mkdir /user/cloudera/pranitha1

2) Moving firstfile to hdfs cloudera 

$ hadoop fs -put /home/cloudera/Downloads/word_list.txt /user/cloudera/pranitha1

3) Appending Second file to First file

$ hadoop fs -appendToFile /home/cloudera/Downloads/shakespeare.txt /user/cloudera/pranitha/word_list.txt

4) Five 5 lines and Last five lines of merged file and saving output in new file 

$ hdfs dfs -cat /user/cloudera/pranitha1/word_list.txt | head -n 5 > Firs5.txt

$ hdfs dfs -cat /user/cloudera/pranitha1/word_list.txt | tail -5 > Last5.txt

5) Merging First and Last five lines files into one 

$ hdfs dfs -cat Last5.txt First5.txt > merged.txt

6) Appending Merged.txt to new file(Thirdfile.txt in hdfs cloudera)
  
$ hadoop fs -appendToFile merged.txt /user/cloudera/pranitha1/Thirdfile.txt

YOUTUBE LINK : https://www.youtube.com/channel/UCn7LG7Q0nqexaQ1yUaBmZiA?view_as=subscriber

1)
![](https://github.com/pranithakarumanchi99/BDP/blob/master/icp1/documentation/1.JPG)


2)
![](https://github.com/pranithakarumanchi99/BDP/blob/master/icp1/documentation/2.JPG)
 


3)
![](https://github.com/pranithakarumanchi99/BDP/blob/master/icp1/documentation/3.JPG)



4)
![](https://github.com/pranithakarumanchi99/BDP/blob/master/icp1/documentation/4.JPG)



5)
![](https://github.com/pranithakarumanchi99/BDP/blob/master/icp1/documentation/5.JPG)



6)
![](https://github.com/pranithakarumanchi99/BDP/blob/master/icp1/documentation/6.JPG)



7)
![](https://github.com/pranithakarumanchi99/BDP/blob/master/icp1/documentation/7.JPG)

