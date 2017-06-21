<h3>Generate the
output (changes or transformations in the data) manually when the 
following tasks are applied on the input text. Show your output in details.</h3>
<p><b>a. Find out the top TF-IDF words for the above input.</b><br>
I am considering stop words aswell.
So the top Tf-IDF words are <br>
(park.,0.9162907318741551)
(fine,0.9162907318741551)
(started,0.9162907318741551)
(John.,0.9162907318741551)
(fat,0.9162907318741551)
(caught,0.9162907318741551)
(chasing,0.9162907318741551)
(fish,0.9162907318741551)
(a,0.9162907318741551)
(trout,0.9162907318741551)
(John,0.9162907318741551)
(rocky,0.5108256237659907)
(little,0.5108256237659907)
(saw,0.5108256237659907)
(brook.,0.5108256237659907)
(bear,0.5108256237659907)
(dog,0.5108256237659907)
(in,0.22314355131420976)
(the,0.22314355131420976)
(The,0.0)
</p>
<p><b>b.Find out the top TF-IDF words for the lemmatized input</b><br>
I am considering stop words aswell.
So the top Tf-IDF for lemmatised words are<br>
(fine,0.9162907318741551)
(park,0.9162907318741551)
(fat,0.9162907318741551)
(catch,0.9162907318741551)
(fish,0.9162907318741551)
(chase,0.9162907318741551)
(start,0.9162907318741551)
(a,0.9162907318741551)
(trout,0.9162907318741551)
(see,0.5108256237659907)
(rocky,0.5108256237659907)
(little,0.5108256237659907)
(brook,0.5108256237659907)
(John,0.5108256237659907)
(bear,0.5108256237659907)
(dog,0.5108256237659907)
(in,0.22314355131420976)
(the,0.0)
(.,0.0)</p><br>
<p><b>c.Find out the top TF-IDF words for the n-gram based input.</b><br>
(fat,2.512305623976115)
(a,2.512305623976115)
(fish,2.512305623976115)
(John,2.512305623976115)
(John.,2.512305623976115)
(chasing,2.512305623976115)
(caught,2.512305623976115)
(started,2.512305623976115)
(park,2.512305623976115)
(trout,2.512305623976115)
(fine,2.512305623976115)
(brook.,2.224623551524334)
(saw,2.0014800002101243)
(dog,2.0014800002101243)
(bear,2.0014800002101243)
(little,2.0014800002101243)
(rocky,2.0014800002101243)
(in,1.6650077635889111)
(The,1.5314763709643886)
(the,1.413693335308005)</p><br>
<br>
<h3>Write a simple spark program to read a dataset and find the W2V Synonyms for the Top TF-IDF Words</h3><br>
<p><b>a.Try without NLP</b></p><br>
<p><b>b.Try with Lemmatization</b></p><br>
<p><b>c.Try with NGrams</b></p><br>