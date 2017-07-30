<h2>Lab Assignment 7</h2><br>
<a href="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/tree/master/Lab-Assignment-7/Source">Source code link</a><br>
<h2>In class question</h2><br>
<b>i. Create  a class hierarchy (classes) for a given domain (e.g., Food, Family) containing at least 5 classes</b><br>
<p>For my assignment, I have chosen the Cricket domain to create ontology.</br>
I have created 5 classes, Player, Game, Country, Team, Venue</p>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-7/Documentation/1i.PNG"><br>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-7/Documentation/1ic.PNG"><br>
<br>
<b>ii. Create properties by specifying domains (subjects) and ranges (objects) (at least 5 properties)</b><br>
<p>I have created the following object properties with Domain and Ranges.<br></p>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-7/Documentation/1ii.PNG"><br>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-7/Documentation/1iic.PNG"><br>
<br>
<b>iii. Prepare a paragraph (in the same domain with your ontology) containing at least 5 sentences (containing at least 10 instances)</b><br>
<p>I have written a few lines for my dataset </p>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-7/Documentation/data.PNG"><br>
<p>I am parsing this data through openIE to retrieve triplets.</p>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-7/Documentation/triplets.PNG"><br>
I am now using these triplets in my ontology.
<b>Generate a knowledge graph including new Individuals and new Triplets by the execution of the knowledge graph generation program.</b>
Using reverse engineering, I have created object properties and individuals for our ontology.<br>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-7/Documentation/indi.PNG"><br><br>
<b>v. Design at least 5 questions and  execute the DL queries with your new knowledge graph</b><br>
query-1 displaying all the games played by australian team<br>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-7/Documentation/q1.PNG"><br>
query-2 displaying all the teams that are playing worldcup<br>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-7/Documentation/q2.PNG"><br>
query-3 displaying the players of Indian team<br>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-7/Documentation/q3.PNG"><br>
query-4 displaying all the venues of the game<br>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-7/Documentation/q4.PNG"><br>
query-5 displaying all teams that played against Pakisthan team<br>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-7/Documentation/q5.PNG"><br>
<br>
<b>Visualize ontologies and report about your results/observations fromthe steps 1-5</b>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-7/Documentation/vis1.PNG"><br>
The ontology was created for a total of 5 classes, 23 triplets, 11 individuals and 7 object properties.<br>
<br>
<br>
<br>
<h2>Take home question</h2>
<b>i. Design your own ontology (classes, hierarchy, object and data properties) based on two datasets from the following datasets</b>
I am using obesity ontology for my project and since I could not find any obesity related data in yahoo question ansering set or squad dataset, I am using three abstracts from medical journals retrieved using PubMed API.
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-7/Documentation/data2.PNG"><br>
<br>
<b>ii. Automatically create a set of individuals and  triplets from your dataset based on classes and properties in your ontology</b>
I am performing triplet extraction and individuals using the dataset.
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-7/Documentation/stage-1.PNG"><br>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-7/Documentation/stage-2.PNG"><br>
<br>
<b>iii. Formulate at least 10 valid and informative queries, implement them using DL queries, and execute them by mapping questions to DL queries. Report the results</b>
query-1 Displaying the diseases mentioned in the dataset<br>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-7/Documentation/qq1.PNG"><br>
query-2 what causes <br>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-7/Documentation/qq2.PNG"><br>
query-3 Treatments mentioned in the dataset<br>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-7/Documentation/qq3.PNG"><br>
query-4 Treatment for Asthma<br>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-7/Documentation/qq4.PNG"><br>
query-5 What targets ThrombinActivity?<br>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-7/Documentation/qq5.PNG"><br>
query-6 Studies mentioned in the dataset<br>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-7/Documentation/qq6.PNG"><br>
query-7 What can contribute to poor asthma control?<br>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-7/Documentation/qq7.PNG"><br>
query-8 What underlies linkobesity<br>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-7/Documentation/qq8.PNG"><br>
query-9 Listing all types of Obesity<br>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-7/Documentation/qq9.PNG"><br>
query-10 What identified extra vascular deposits?<br>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-7/Documentation/qq10.PNG"><br>
<br>
<b>iv. Conduct Machine Learning Tasks with the Yahoo Questions/Answers datasets at</b><br>
I have done k-means clustering and LDA on the dataset<br>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-7/Documentation/satge-2.PNG"><br>
<b>Visuaization</b><br>
<img src="https://github.com/meghanagabhushan/Knowledge-Discovery-Management-Assignments/blob/master/Lab-Assignment-7/Documentation/visualization.PNG"><br>




