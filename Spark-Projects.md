### Employee Performance Analysis
* Dataset - Historical HR data of all employees
* Your company is prototyping a product that would take historical data of any client company's employees.
* This product is deployed in client's premises/client's cloud.
* It will show analysis of employee performance using all params like working hours, emp-projects, half-yearly ratings, leaves etc.
* A web server will be running where one can see the analysis of past & current employees using various factors.
* WebUI will take user inputs & run spark application for getting analysis. This analysis will be sent to web server, where all analysis will be displayed. 
* Currently, 2 clients are evaluating this product. 
#### 
My role - As an Scala & Spark developer, I wrote modules to parse data coming from web server. Generating spark configuration & arguments to run the query. Pushing information & content generated into cache server. Web server would read data from cache server & display to user

### URI Click Analysis
* Client - (An ecom company) have multiple websites/URLs to monitor. He wants to figure out live analysis of all his products.
* Kafka will be streaming all the information obtained from webservers. 
* Spark Streaming modules will be subscribed to kafka & processing live information coming from them.
* Spark application should do analysis of product view information & send the analysis to webUI.
* Saving click information in HIVE table for historical data analysis.
#### 
My role - Using structured spark streaming, doing analysis on live data. And, historical analysis using spark frames.