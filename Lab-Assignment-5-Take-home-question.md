<h5>Using both own dataset and yahoo dataset</h5>
<b>a. Dataset : I am choosing the exercise&diet and heart diseases dataset from the yahoo answer set. I am my dataset with the hosen yahoo dataset</b><br>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-5/documentation/question-2/dataset2.PNG"><br>
<b>b. Report on the results on clustering your questions/answers datasets:  K-Means vs LDA </b><br>
LDA Output<br>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-5/documentation/question-2/lda1.PNG"><br>
K-means Output<br>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-5/documentation/question-2/kmeans1.PNG"><br>
You can see that in the LDA output it discovers 20 topics for our fitness and yahoo dataset like- stress, breadth, digestion, anxiety, artery, transfusion, primary etc. Similarly, Kmeans is generating k=5 clusters for our fitness dataset. In ext files, 1,5,7,8 and 9 we are talking about all those things that is good for health so it is clustering into class-0 and so on.
<br>
<br>
<b>c. Report on the results on the different Feature Vectors used in classification on your questions/answers datasets</b><br>
<b>1)FV1: Data => NLP => TF==> Feature Vector </b><br>
I am saving the tf vectors in a file. you can see the generated file on the left hand side.<br>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-5/documentation/question-1/1c1-code.PNG"><br>
Screenshots of the output vectors<br>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-5/documentation/question-1/1c1-op1.PNG"><br>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-5/documentation/question-1/1c1-op2.PNG"><br>
<b>2)FV2: Data => NLP => TFIDF => Feature Vector </b><br>
<p>Screenshot of code<br>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-5/documentation/question-1/1c2.PNG"><br>
I am saving the tf-idf vectors in a file. you can see the generated file on the left hand side.<br>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-5/documentation/question-1/1c2-code.PNG"><br>
Screenshots of the output vectors<br>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-5/documentation/question-1/1c2-op1.PNG"><br>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-5/documentation/question-1/1c2-op2.PNG"><br>
<b>3)FV3: Data => TFIDF  => Feature Vector</b><br>
<p>Screenshot of code<br>
I am writing another method to preprocess without NLP and obtain the tfidf vectors
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-5/documentation/question-1/1c3-code.PNG"><br>
I am saving the tfidfvectors in a file. you can see the generated file on the left hand side.<br>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-5/documentation/question-1/1c3-code2.PNG"><br>
Screenshots of the output vectors<br>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-5/documentation/question-1/1c3-op1.PNG"><br>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-5/documentation/question-1/1c3-op2.PNG"><br>
<b>d. Conduct and compare the following Classification Algorithms using different feature vectors (FV1, FV2, FV3)</b><br>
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
<img src="nb1-code.PNG"><br>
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
<h6>3. Decision Trees </h6><br>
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
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-5/documentation/question-1/table.PNG"><br>
<br>
<h4>Question Answering</h4><br>
Question parsing <br>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-5/documentation/question-1/question.PNG">
I am using the clustering in order to find the similar topics for a particular topic from yahoo question answering set
<br>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-5/documentation/question-1/parsing.PNG"><br>
finding related topics<br>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-5/documentation/question-1/parsing2.PNG"><br>
Results<br>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-5/documentation/question-1/answer.PNG"><br>
