# Data Quality Rule
A DQ rule is nothing but a business rule or an English statement about how a data element must behaves in-order to effectively helps data owners in their day to day job, means a business person or a data owners would like to monitor the health of  data like *how many of my customers are having valid phone numbers*  or may be they wanted to *get the success ratio of all of newly registered customers providing the correct address or not*.

First thought on how to execute this rule..?  - It is simple SQL analytical query but how to implement if business wanted to execute or switching from one system to another system to execute and monitor- this is the problem when implementing  using any of the traditional transformation tools - because every time data pipeline logic will be changed if source tables changes.  In order to achieve this  *DQHub avoids the source table dependency, separates the code logic with in the applications and manages in the centralised repository in the form of *libraries*. - DQHub Engine executes the Rules / Business rules using *Rule Libraries* or  *Natural language processing*.

# Handshaking between IT and Business Team
