<h3>Classification and clustering using my own dataset</h3><br>
<h5>a. Dataset:Your own dataset</h5><br>
<p>I am using my own fitness dataset with aerobics, yoga, exercise and gym as my sub datasets.<br>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-5/documentation/question-1/dataset.PNG"></p>
<h5>b. Conduct  and compare K-Means vs LDA</h5>
<p>LDA output<br>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-5/documentation/question-1/lda1.PNG"><br>
Kmeans output<br>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-5/documentation/question-1/kmeans1.PNG"><br>
</p><br>
You can see that in the LDA output it discovers 20 topics for our fitness dataset like- stress, breadth, digestion, anxiety etc. Similarly, Kmeans is generating k=5 clusters for our fitness dataset. In ext files, 1,5,7,8 and 9 we are talking about all those things that is good for health so it is clustering into class-0 and so on.
<br>
Both in LDA and Kmeans, we have specify the number of topics or number of clusters needed.
K-means is going to partition the N documents in K disjoint clusters. On the other hand, LDA assigns a document to a mixture of topics. 
 <br>
<h5>c.Conduct and compare Different Feature Vectors</h5><br>
<h6>1)FV1: Data => NLP => TF==> Feature Vector</h6><br>
<p>Screenshot of code<br>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-5/documentation/question-1/1c1.PNG"><br>
I am saving the tf vectors in a file. you can see the generated file on the left hand side.<br>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-5/documentation/question-1/1c1-code.PNG"><br>
Screenshots of the output vectors<br>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-5/documentation/question-1/1c1-op1.PNG"><br>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-5/documentation/question-1/1c1-op2.PNG"><br>
<h6>2)FV2: Data => NLP => TFIDF => Feature Vector </h6><br>
<p>Screenshot of code<br>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-5/documentation/question-1/1c2.PNG"><br>
I am saving the tf-idf vectors in a file. you can see the generated file on the left hand side.<br>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-5/documentation/question-1/1c2-code.PNG"><br>
Screenshots of the output vectors<br>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-5/documentation/question-1/1c2-op1.PNG"><br>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-5/documentation/question-1/1c2-op2.PNG"><br>
<h6>3)FV3: Data => TFIDF  => Feature Vector</h6><br>
<p>Screenshot of code<br>
I am writing another method to preprocess without NLP and obtain the tfidf vectors
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-5/documentation/question-1/1c3-code.PNG"><br>
I am saving the tfidfvectors in a file. you can see the generated file on the left hand side.<br>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-5/documentation/question-1/1c3-code2.PNG"><br>
Screenshots of the output vectors<br>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-5/documentation/question-1/1c3-op1.PNG"><br>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-5/documentation/question-1/1c3-op2.PNG"><br>
<h5>d. Conduct and compare the following Classification Algorithms using different feature vectors (FV1, FV2, FV3)</h5><br>
<h6>1. Random Forest </h6><br>
<b>FV1=>Random Forest</b><br>
<p>Code for saving vectors</p><br>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-5/documentation/question-1/rf1-code.PNG"><br>
Output Vectors<br>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-5/documentation/question-1/rf1-op.PNG"><br>
<b>FV2=>Random Forest</b><br>
<p>Code for saving vectors</p><br>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-5/documentation/question-1/rf2-code.PNG"><br>
Output Vectors<br>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-5/documentation/question-1/rf2-op.PNG"><br>
<b>FV3=>Random Forest</b><br>
<p>Code for saving vectors. Writing a method without NLP-</p><br>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-5/documentation/question-1/rf3-code.PNG"><br>
Output Vectors<br>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-5/documentation/question-1/rf3-op.PNG"><br>
<br>
<h6>2. Naive Bayes </h6><br>
<b>FV1=>Naive Bayes</b><br>
<p>Code for saving vectors. Writing a method without NLP-</p><br>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-5/documentation/question-1/nb1-code.PNG"><br>
Output Vectors<br>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-5/documentation/question-1/nb1-op.PNG"><br>
<b>FV2=>Naive Bayes</b><br>
<p>Code for saving vectors. Writing a method without NLP-</p><br>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-5/documentation/question-1/nb2-code.PNG"><br>
Output Vectors<br>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-5/documentation/question-1/nb2-op.PNG"><br>
<b>FV3=>Naive Bayes</b><br>
<p>Code for saving vectors</p><br>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-5/documentation/question-1/nb3-code.PNG"><br>
Output Vectors<br>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-5/documentation/question-1/nb3-op.PNG"><br>
<br>
<h6>1. Decision Trees </h6><br>
<b>FV1=>Decision Trees</b><br>
<p>Code for saving vectors</p><br>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-5/documentation/question-1/dt1-code.PNG"><br>
Output Vectors<br>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-5/documentation/question-1/dt1-op.PNG"><br>
<b>FV2=>Decision Trees</b><br>
<p>Code for saving vectors</p><br>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-5/documentation/question-1/dt2-code.PNG"><br>
Output Vectors<br>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-5/documentation/question-1/dt2-op.PNG"><br>
<b>FV3=>Decision Trees</b><br>
<p>Code for saving vectors</p><br>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-5/documentation/question-1/dt3-code.PNG"><br>
Output Vectors<br>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-5/documentation/question-1/dt3-op.PNG"><br>
<br>
