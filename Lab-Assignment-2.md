<h3>Generate the output (changes or transformations in the data) manually when the following Spark tasks are applied on the input text. Show your output in details.</h3><br>
<h3>a.Map vs FlatMap</h3><br>
<p>map :It returns a new RDD by applying a function to each element of the RDD.   Function in map can return only one item.</p><br>

<p>flatMap: Similar to map, it returns a new RDD by applying  a function to each element of the RDD, but output is flattened.<br>
Also, function in flatMap can return a list of elements (0 or more)</p><br>

<p>Consider the following text :</p><br>
<p>The dog saw John in the park.<br>
The little bear saw the fine fat trout in the rocky brook.</p><br>
<br>
<p>Now, if you run a flatMap on the textFile rdd<br>
words = linesRDD.flat
Map(x -> List(x.split(“ “)))<br>
['The','dog','saw', 'John', 'in', 'the', 'park','The', 'little', 'bear', 'saw', 'the', 'fine', 'fat', 'trout', 'in', 'the', 'rocky', 'brook']<br>
</p><br><br>
<p>Now, if you run a map on the textFile rdd<br>
words = linesRDD.map(x -> List(x.split(“ “)))<br>
['The','dog','saw', 'John', 'in', 'the', 'park'],['The', 'little', 'bear', 'saw', 'the', 'fine', 'fat', 'trout', 'in', 'the', 'rocky', 'brook']<br>
</p>
<br>
<h3>b. Map Reduce</h3><br>
<h3>c. Group by Starting Letter (Draw diagram how the spark methods used changes the data similar wordcount diagram as shown below)</h3><br>
<p>The following shows the map reduce function</p><br>
<img src="https://github.com/meghanagabhushan/CS5560-MeghaNagabhushan-LabSubmission/blob/master/Lab-Assignment-2/Documentation/mp.PNG"><br>
<p>The following shows the mapreduce diagram</p><br>
<img src="https://github.com/meghanagabhushan/CS5560-MeghaNagabhushan-LabSubmission/blob/master/Lab-Assignment-2/Documentation/diag1.jpeg"><br>
<br><br>

<p>We can see that map() function ends up with an RDD of lists and flatMap() function ends up with an RDD of the elements in those lists</p><br>

<br><br><br>
<h3>Write a simple spark program to read a dataset and group each word by the starting letter of its lemmatized word (in this exercise, we assume case-not-sensitive).</h3><br>
<h3>a.Write a function Fin Java using CoreNLP to extract Lemmatized Words </h3><br>
<p>Lemmatization is the process of obtaining dictionary word for the given word.</p><br>
<p>The lemmatized words are then stored in the list.</p><br>
<img src="https://github.com/meghanagabhushan/CS5560-MeghaNagabhushan-LabSubmission/blob/master/Lab-Assignment-2/Documentation/list.PNG"><br>
<p>After removing the punctuation from the list, we are storing the words in a file</p><br>
<img src="https://github.com/meghanagabhushan/CS5560-MeghaNagabhushan-LabSubmission/blob/master/Lab-Assignment-2/Documentation/file.PNG"><br>
<h3>b.Call the function F from a SparkTransformationfunction</h3><br>
<p>I am performing spark transformation and action to group by their starting letter.</p><br>
<img src="https://github.com/meghanagabhushan/CS5560-MeghaNagabhushan-LabSubmission/blob/master/Lab-Assignment-2/Documentation/partition.PNG"><br>
<p>Changes made in the sbt file</p><br>
<img src="https://github.com/meghanagabhushan/CS5560-MeghaNagabhushan-LabSubmission/blob/master/Lab-Assignment-2/Documentation/sbt.PNG"><br>
<p>The output of the mapreduce function</p><br>
<img src="https://github.com/meghanagabhushan/CS5560-MeghaNagabhushan-LabSubmission/blob/master/Lab-Assignment-2/Documentation/output-p1.PNG"><br>
<img src="https://github.com/meghanagabhushan/CS5560-MeghaNagabhushan-LabSubmission/blob/master/Lab-Assignment-2/Documentation/output-p2.PNG"><br>
<p>You can see in the above output file that provoking has been lemmatized to provoke and assigning has been lemmatized to assign.</p><br>
<br><br><br>

<h3>Create a simple question answering system as an extension of the dataset and tasks done in (2). Continuation from Tutorial 1B. Make sure to use at least two Spark Transformations and two Spark Actions.</h3><br>
<p>Screenshot of the previous question answering system</p><br>
<p>We are first reading the dataset</p><br>
<img src="https://github.com/meghanagabhushan/CS5560-MeghaNagabhushan-LabSubmission/blob/master/Lab-Assignment-2/Documentation/Q3/readFile.PNG"><br>
<p>We are now creating lists for all the categories of NER. We are writing the person list into the file.</p><br>
<img src="https://github.com/meghanagabhushan/CS5560-MeghaNagabhushan-LabSubmission/blob/master/Lab-Assignment-2/Documentation/Q3/listandfile.PNG"><br>
<p>We are doing map reduce on this file so that we can use it in our question answering system.We are performing two actions and two transformations.</p><br>
<img src="https://github.com/meghanagabhushan/CS5560-MeghaNagabhushan-LabSubmission/blob/master/Lab-Assignment-2/Documentation/Q3/mp.PNG"><br>
<p>Using the map reduce output we can execute the following question</p><br>
<img src="https://github.com/meghanagabhushan/CS5560-MeghaNagabhushan-LabSubmission/blob/master/Lab-Assignment-2/Documentation/Q3/qa.PNG"><br>
<p>We are getting the words from the output file generated by the mapreduce function</p><br>
<img src="https://github.com/meghanagabhushan/CS5560-MeghaNagabhushan-LabSubmission/blob/master/Lab-Assignment-2/Documentation/Q3/output.PNG"><br>
<p>Actions and Transformations Diagram</p><br>
<img src="https://github.com/meghanagabhushan/CS5560-MeghaNagabhushan-LabSubmission/blob/master/Lab-Assignment-2/Documentation/Q3/diag2.jpeg">
