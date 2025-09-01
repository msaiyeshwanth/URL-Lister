# **Solution:**

I utilized existing WordCount1.java file and made changes to adapt it for counting Urls in UrlCount.java file. Major changes are in the Mapper class. 

The Mapper class of WordCount1.java uses the StringTokenizer to break the text into words but for the Mapper class of UrlCount.java, I used Pattern and Matcher to find and extract Urls using regex with "href=\"[^\"]*\"" and then I cleaned the string by removing href, = and " to extract Url only.

I also modified the [Makefile](Makefile) to adapt it for urlCount.java and then for Hadoop cluster on Dataproc.
For Hadoop Cluster I made additional changes for run command: 

run: UrlCount.jar
	hdfs dfs -rm -r -f /user/student-01-709fb1562035/output
	time hadoop jar UrlCount.jar UrlCount input output

# **Software Requirements:**

1. Java
2. Hadoop
3. Csel
4. Dataproc
5. Git

# **Resources:**
1. https://www.w3schools.com/java/java_regex.asp
2. https://hadoop.apache.org/docs/r3.0.3/hadoop-mapreduce-client/hadoop-mapreduce-client-core/MapReduceTutorial.html
3. https://www.markdownguide.org/cheat-sheet/


# **Output (Csel):**

[output link: output/part-r-00000](output/part-r-00000)

| URL                            | Count |
|---------------------------------|-------|
| /wiki/Doi_(identifier)          | 18    |
| /wiki/ISBN_(identifier)         | 18    |
| /wiki/MapReduce                 | 7     |
| /wiki/S2CID_(identifier)        | 14    |
| mw-data:TemplateStyles:r1129693374 | 7  |
| mw-data:TemplateStyles:r1238218222 | 128 |
| mw-data:TemplateStyles:r886049734  | 12  |

# **About Combiner:**

In the UrlCount and WordCount I used/developed, there is a seperate combiner class and reducer class. A Combiner is typically used in MapReduce to optimize data transfer between the Mapper and Reducer by performing local reductions. The absence of a filtering condition in the Combiner does not affect the correctness of the WordCount or UrlCount.

But if I set Combiner class on Reducer class like the Hadoop tutorial, now the Combiner will have filtering condition (>5) and this can lead to incorrect results due to premature aggregation and filtering. Combiner may locally discard URLs/Words with less than 5 counts in one chunk, even though the total count across all chunks could exceed 5. This premature filtering can lead to missing valid URLs in the final output. Since the Combiner is an optional optimization, it can interfere with the logic of requiring global counts before filtering. 

# **2 Workers vs 4 Workers:**

### **2 Workers Output and Execution Time:**

![2 Workers](2%20workers.png)

User Time: 14.70 seconds

System Time: 0.88 seconds

Elapsed Time: 1:07.98 (67.98 seconds)

CPU Usage: 22%

### **4 Workers Output and Execution Time:**

![4 Workers](4%20workers.png)

User Time: 14.16 seconds

System Time: 0.78 seconds

Elapsed Time: 1:12.19 (72.19 seconds)

CPU Usage: 20%

The 2 Workers configuration took 67.98 seconds, which is faster than the 4 Workers configuration taking 72.19 seconds. The surprising outcome I noticed is there is no big difference in total execution time with 2 and 4 worker nodes. Also increasing the number of nodes from 2 to 4 resulted in a longer execution time. CPU usage was more for 2 Workers compared to 4 Workers.
