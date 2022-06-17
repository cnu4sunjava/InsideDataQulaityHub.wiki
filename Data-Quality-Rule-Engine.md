This page talks about the Idea to implement *Rule Engine*
Rule Engine is nothing but a program which can be developed using combination of Spark and Scala programming or it is choice for engineer may be .Net

# Functionality of the Rule Engine

1. Read the Technical Specification Document -  this could be excel or json or rdbms rows

    
![image](https://user-images.githubusercontent.com/83226793/174213762-6d11d004-5ca3-4b29-894b-1863b7496136.png)


2. Perform the validation 
       write custom java code to validate incoming technical json specification document is valid or not
3. Iterate each rule , form the Spark Sql or Snow SQL , map the rule with SQL based on Rule Type

![image](https://user-images.githubusercontent.com/83226793/174215709-ad7cea8c-b0c6-4535-bfb4-f1b9e38e88a9.png)

4. Prepare the Data Frames and then run the all filters and Rule Queries on the specified system 

![image](https://user-images.githubusercontent.com/83226793/174215979-788ab7fe-c2c8-49e1-a52a-1eaf81659027.png)

if rule count and filter count are not the same then perform left antijoin to remove the records 

![image](https://user-images.githubusercontent.com/83226793/174216375-693277d6-cc20-4a74-8e5e-606fbcb525a3.png)

5. Persisting Rule metrics to capture non-compliant records
 Once the filter and rules applied then save the non-complaint rules into any storage area ex: hdfs,

![image](https://user-images.githubusercontent.com/83226793/174216700-3a0d257c-6307-494c-8c45-ac7b587cf840.png)


