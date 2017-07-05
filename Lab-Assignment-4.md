
<a href="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/tree/master/Lab-Assignment-4">Link to the source code</a>
<h3>Write a simple spark program to read a dataset and do the following tasks</h3><br>
 
<h4>a.	Extract Triplets using OpenIE</h4><br>
<p>Extracting triplets for my dataset using openIE<br>
OpenIE generates triplets which we are saving in a file so that we can use it later for question answering system</p><br>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-4/Documentation/1a-output.PNG"><br>
<p>We are able to extract some important information like "Michelle Obama could help court female vote"</p><br>
screenshot of saving the file using bufferedwriter in the code<br>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-4/Documentation/1a-save.PNG"><br>
<br>
<br>
<h4>b.Extract Semantic Meaning using ConceptNet</h4><br>
<p>We are trying to find the result for rel="partof" and end="media" for our dataset<br>
We are saving the results in a file using Bufferedwriter. We will be using this file in our Question Answering system.<br>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-4/Documentation/1b-code.PNG"><br>
Screenshot of the output<br>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-4/Documentation/1b-output.PNG"><br>
Screenshot of the saved file.<br>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-4/Documentation/1b-file.PNG">
</p><br>
<br>
<h4>c. Extract Synonyms using WordNet</h4><br>
<p>I have extracted the synonyms for "republican" for my dataset using wordnet.<br>
Here is the screenshot of the output<br>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-4/Documentation/wordnet-output.PNG"><br>
I am saving the results in a text file in order to use it in my question answering system<br>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-4/Documentation/wordnet-code.PNG"><br>
Screenshot of the file generated with the results<br>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-4/Documentation/wordnet-file.PNG"><br>
</p>
<br>
<br>
<h4>d. Group the Data into LDA in below given pipeline and compare results</h4><br>
<p>i. Data=>LDA<br>
Converting data into LDA.
I am saving the LDA output in the file<br>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-4/Documentation/lda1.PNG"><br>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-4/Documentation/lda-file1.PNG"><br>
ii. Data=> NLP =>LDA<br>
We are performing NLP on the dataset and storing the output in text file and retrieving the values for LDA <b>You can observe that the word immediately has been converted to immediate in the output since we have lemmatised it in NLP</b><br>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-4/Documentation/1d/tflemma-output.PNG"><br>
iii. Data=>NLP=>StopWord=>LDA<br>
Lemmatised words from the dataset,
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-4/Documentation/1d/lemmaoutput.PNG"><br>
Using stopword array,<br>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-4/Documentation/1d/stopwords.PNG"><br>
Using the stopword array to remove unwanted words and performing LDA<br>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-4/Documentation/1d/stopwordLDA.PNG"><br>
Output after stopword removal and lemmatization,<b>You can observe that words like s,put has been removed from the actual output<br>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-4/Documentation/1d/op.PNG"><br>
iv. Data=>NLP=>StopWord=>TFIDF=>LDA<br>
Performing NLP,<br>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-4/Documentation/tflemma-code.PNG"><br>
Answers.values generated after NLP<br>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-4/Documentation/tflemma-output.PNG">
Using Answers.values in LDA,<br>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-4/Documentation/1d/running-tflemma.PNG"><br>
Final LDA output,<br>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-4/Documentation/1d/tflemma-output.PNG">
<br>
Comapring the results,
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-4/Documentation/diag.jpg"><br>
</p>
<br>
<br>
<h3>Create a simple question answering system as an extension of the dataset and tasks done in (1).
Continuation from Tutorial 3.</h3><br>
<h4>a. Use OpenIE for triplet extraction</h4><br>
<p>To use openIE results, I have first formatted the data in order to remove some unnecessary special characters. I am using the formatted data in my question answering system.
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-4/Documentation/qa-open1.PNG"><br>
As you can see in the screenshot, I am reading out all the Michelle Obama triplets in the output. This helps us to know what was the contribution of Michelle Obama<br>
Screenshot of the output<br>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-4/Documentation/qa-open2.PNG"><br>
From the output, we can get interesting facts like, <b>Michelle Obama could help court female vote</b><br>
</p><br>
<h4>b. Use ConceptNet to enhance the semantic meaning of entities</h4><br>
<p>
I am using the file generated during the concept net execution with rel = "part of" and end="media"<br>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-4/Documentation/qa-cn1.PNG"><br>
I am using this to answer questions regarding and its part in the dataset and generate semantic meaning
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-4/Documentation/qa-cn2.PNG"><br>
</p><br>
<h4>c. Use WordNet and LDA to enhance the answers and reformulate or group
questions</h4><br>
<p>
 I am using the saved wordnet output file for our question answering system<br>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-4/Documentation/qa-wn1.PNG"><br>
Finding the similar words to "president" using wordnet
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-4/Documentation/qa-wn2.PNG">
</p>
<p>
I am using LDA in question answering system to access the important words in the dataset<br>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-4/Documentation/qa-lda1.PNG">
Here in the questioning answering system, i am trying all the important topics in the dataset using LDA
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-4/Documentation/qa-lda2.PNG">
</p>


