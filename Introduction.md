# Introduction

## 1.1. Introduction to the topic

The process of storing employee records for many companies poses a challenge. Until 2019, all employee annexes had to be collected in paper form. This caused a number of problems in the event of loss or accidental destruction of paper documents.
With the regulation of the Minister of Family, Labour and Social Policy of 10 December 2018 on employee documentation [6], it became possible to completely or partially store employee documentation in digital form.

## 1.2. Embedding the problem in the field

The concept of maintaining employee records entirely in paper form is not desirable. Such an approach creates a number of problems, such as difficulty in verifying the completeness of annexes, long searches, and weak protection against theft or damage.
Currently, there are many solutions available on the market that provide electronic storage of paper documents. Unfortunately, few of these proposals are adapted for small businesses, which often want to have access to employee profiles in addition to the ability to collect records. Applications that offer organizational management capabilities are usually very complex and difficult to use. Setting up such a system often requires the hiring of specialized personnel or outsourcing the customization of the system to an external company, which is a significant expense for small businesses.
For this reason, the idea of creating a web application that allows for storing documents related to the work cycle of employed individuals and combines elements of company management with ease of use arose.

## 1.3. Objective of the work

The aim of this work was to create a web application that works as an e-employee file, i.e., a program for storing employee records. The system is mainly intended for small businesses that do not have an advanced organizational structure, allowing for ease of use even for individuals outside of the HR department.
The application contains several types of users who differ in their permissions for viewing and configuring. The division of users into groups allows for data protection and limits the editing of information to unauthorized individuals.
The data stored in the system is primarily personal information about employees, their address data, information about their position, and PDF documents related to employment, such as various annexes, contracts, and medical declarations. The application's task is to collect PDF documents, but not to create or edit them.

## 1.4. Scope of work

The system consists of a server-side and a front-end part. The server-side, where the application logic is implemented, directly connects to the database and is based on REST API architecture. The front-end uses endpoints exposed by the server and enables interaction with the user. A significant advantage of separating the logic from the user interface is easy replacement of the front-end part.
The scope of work includes implementing a user verification and login system based on JWT tokens, the ability to create and delete users and teams, add and retrieve documents from the database, and the visual design of the application.