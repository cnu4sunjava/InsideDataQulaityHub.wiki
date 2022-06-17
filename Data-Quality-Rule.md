# Data Quality Rule
A DQ rule is nothing but a business rule or an English statement about how a data element must behaves in-order to effectively helps data owners in their day to day job, means a business person or a data owners would like to monitor the health of  data like *how many of my customers are having valid phone numbers*  or may be they wanted to *get the success ratio of all of newly registered customers providing the correct address or not*.

First thought on how to execute this rule..?  - It is simple SQL analytical query but how to implement if business wanted to execute or switching from one system to another system to execute and monitor- this is the problem when implementing  using any of the traditional transformation tools - because every time data pipeline logic will be changed if source tables changes.  In order to achieve this  *DQHub avoids the source table dependency, separates the code logic with in the applications and manages in the centralised repository in the form of *libraries*. - DQHub Engine executes the Rules / Business rules using *Rule Libraries* or  *Natural language processing*.

# Handshaking between IT and Business Team
Handshaking is very important because there are many questions for technical team that how to implement Rule and what is the source input - this is where information portals come into picture for business to define more and more rules continuously - information portals could be any Data Governance Workbench to link Data Quality Rule with Business Term or data domain.
# Business Rule Definition / Defining Data Quality Rule in  Data Governance Tool
   Business or custodian of the Data or Data owners defines the English statement for a given *KDE*, what is KDE..? - in simple terms Key Data Element in other words technically - column or composite columns in the table to describe the subject - means, Customer, Supplier...etc 

## List of Data Governance Tools in the market
 
1. OvalEdge
1. Truedat
1. Integrate.io
1. Alation
1. Dataddo
1. Atlan
1. Collibra
1. IBM Data Governance
1. Talend
1. Informatica
1. Alteryx
1. A.K.A
1. Clearswift Information Governance Server
1. Datattoo
1. Cloudera Enterprise
1. Datum

# Data Quality Rule Parameters
Business consider the list of parameters to define the Data Quality Rule in Governance workbench or any custom information portals,

sample Rule Parameters are 
1. Name: Name of the standard data quality rule
1. Description: Description of the logic for the  data quality rule
1. Reference Number: Unique identifier for each object. 
1. Type: Select the type of DQ Rule 
1. Technical Description: A technical description of the rule logic. Can include SQL or pseudo SQL
1. Technical Rule Reference: Option to link the rule with a rule specification or rule mapplet..etc
1. Rule Status: Status of DQ Rule
1. Lifecycle: Lifecycle status of the object
1. Criticality: Level of criticality for standard DQ rule
1. Frequency: The frequency at which you want to run the rule and retrieve data quality metics
1. At: Select time for the execution of the rule
1. Green/Amber Target: A number from 0 to 100 that indicates the threshold value for the green/amber color


sample reference from Informtica
![image](https://user-images.githubusercontent.com/83226793/174204282-824da71c-619d-4552-b936-7cd99bfde2f1.png)


# Technical Rule equivalent to Business Rule
Once the project team completes the initial discussion with Business, team required to fill the technical document/information like source system, data Fields, location of the data and Rule filter and Rule condition and feed this information to  * DQ Hub Rule Engine* to execute.
sample json format of Technical Rule 

![image](https://user-images.githubusercontent.com/83226793/174206417-dff4e6f7-66be-49f7-8e1b-0d37241700e6.png)
