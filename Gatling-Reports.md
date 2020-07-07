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


### 3.2 Details




