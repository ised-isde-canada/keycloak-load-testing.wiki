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

_3.1.1_ The admin user must be able to filter their student memberships by the academic program (undergraduate or graduate level) specified in their application. 
	
_3.1.2_ The admin user must be able to filter the memberships from industry professionals by the Technical Discipline they specify in their application (i.e.: Advanced Energy Systems, Biomechanics and Biomedical Eng., Codes and Standards, Computational Mechanics etc.).

_3.1.3_ The industry professional applying to become a member via the form on the CSME website must select one or many fields as Technical Discipline(s) in order for their application to be accepted by the system.

_3.1.4_ The industry professional applying to become a member via the form on the CSME website must specify their gender as either M, F or Other for their application to be accepted by the system.

_3.1.5_ The student applying to become a member via the form on the CSME website must specify their gender as either M, F or Other for their application to be accepted by the system.

_3.1.6_ The student or industry professional seeking to apply for a membership via the application on the CSME website should be able to do so without further modifications to the process with the exception of the features mentioned in points 2.2.3 - 2.2.5 of this System Requirements document.

### 3.2 Quality of Service

#### 3.2.1 Performance

The implementation of functional requirements 3.1.1 - 3.1.5 must not cause any degradation in terms of response time or execution time to the CSME Membership System.

#### 3.2.2 Security

The development and testing of the newly implemented features must be done in a development environment that mimics the live system without directly affecting it so as to maintain the credibility and authenticity of the information collected by the Membership System.


