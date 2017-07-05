
<a href="">Link to the source code</a>
<h3>Write a simple spark program to read a dataset and do the following tasks</h3><br>
 
<h4>a.	Extract Triplets using OpenIE</h4><br>
<p>Extracting triplets for my dataset using openIE<br>
OpenIE generates triplets which we are saving in a file so that we can use it later for question answering system</p>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-4/Documentation/1a-output.PNG"><br>
<p>We are able to extract some important information like "Michelle Obama could help court female vote"</p><br>
screenshot of saving the file using bufferedwriter in the code
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-4/Documentation/1a-save.PNG"><br>
<br>
<br>
<h4>b.Extract Semantic Meaning using ConceptNet</h4><br>
<p>We are trying to find the result for rel="partof" and end="media" for our dataset<br>
We are saving the results in a file using Bufferedwriter. We will be using this file in our Question Answering system.
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-4/Documentation/1b-code.PNG"><br>
Screenshot of the output
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-4/Documentation/1b-output.PNG"><br>
Screenshot of the saved file.
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-4/Documentation/1b-file.PNG">
</p><br>
<br>
<h4>c. Extract Synonyms using WordNet</h4><br>
<p>I have extracted the synonyms for "republican" for my dataset using wordnet.<br>
Here is the screenshot of the output<br>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-4/Documentation/wordnet-output.PNG">
I am saving the results in a text file in order to use it in my question answering system<br>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-4/Documentation/wordnet-code.PNG">
Screenshot of the file generated with the results
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-4/Documentation/wordnet-file.PNG">
</p>
<br>
<br>
<h4>d. Group the Data into LDA in below given pipeline and compare results</h4><br>
<p>i. Data=>LDA<br>

