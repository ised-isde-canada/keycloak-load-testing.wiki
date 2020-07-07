## Explanation of Gatling Load Test results


Table of Contents
=================
* 1 [Introduction](#1-introduction)
  * 1.1 [Document Purpose](#11-document-purpose)
* 2 [Test Scenario breakdown](#2-test-scenario-breakdown)
  * 2.1 [Scenario Overview](#21-scenario-overview)
* 3 [Gatling Report](#3-gatling-report)
  * 3.1 [Global](#31-global)
  * 3.2 [Details](#32-details)

## 1. Introduction  

### 1.1 Document Purpose
The goal of this document is to explain the results produced by gatling following the execution of the Load Test Scenario written for the ISED Keycloak Demo (kc-demo) server. 

## 2. Test Scenario Breakdown

_NOTE : The default gatling report settings determine a failed request as a request taking longer than 1200 ms to execute._

### 2.1 Scenario Overview
This test runs a total of six (6) HTTP requests to the kc-demo server:
1. _First unauthenticated request_ : Simple verification of the link to the test realm in kc-demo. 
2. _Login for basic user_ : Sends a request to realm's login page and completes an auth request for a test user.
3. _Logout for basic user_ : Ends the connection to the realm for previous test user.
4. _Second unauthenticated request_ : Similar to 1, returns from the logout redirect page to the main test realm page.
5. _Login for realm admin_ : Similar to 2, however the test user for this auth request has access to admin endpoints in the test realm and is automatically redirected to one of them upon login. 
6. _Logout for realm admin_ : Similar to 3

## 3. Gatling Report

### 3.1 Global
There are a total of 7 sections on the main page of the report.

![Global information](https://user-images.githubusercontent.com/31967843/86807955-5f767b00-c048-11ea-8c29-452c5b38579c.png)

> i. Global information 

In this section we see the graph on the left shows the total number of users that were active throughout the execution of the test scenario and separates the number of requests made by the time they took to complete. _NOTE : The settings used to obtain this report remained the same as the default gatling settings. These time brackets are configurable._ 

The graph on the right shows the number of users per HTTP requests. As was mentioned above, this test scenario was composed of 6 different HTTP requests. From this graph we see that the number of users set for this test was 250. 

![Test table](https://user-images.githubusercontent.com/31967843/86810890-5c30be80-c04b-11ea-9cad-a6bed3608c95.png)

> ii. Statistics

In this table, we see the HTTP requests from the test scenario along side their respective total number of passed and failed requests, the percentage of requests that failed, the min, max and mean response times as well as response times per percentiles. _NOTE : Changes in these percentile response time in this table and in the graph representing this information should be monitored as they are representative of the changes in max, min and median response times for this kc server. More information on percentiles can be found in [this article](https://www.dynatrace.com/news/blog/why-averages-suck-and-percentiles-are-great/)_.

> iii - vii. Statistics represented over time

The remainder of the sections on the Global Information page display the information found in the statistics table over the course of the execution of the test. 

### 3.2 Details

Under this tab, the report details the information found on the Global Information page by HTTP request made during the test. From this we can easily identify which of the requests had the highest max response time and mean.


