# Introduction

Having a Public Website is a minimum requirement for most Companies and Enterprises (and some people). One characteristic of these sites is that they do not experience much traffic, but still have to provide the user the experience they are used to from bigger web sites. This means high availability and low latency. Another characteristic of these sites is that the content is rarely changed once created, and when changed, only by a few people with high knowledge about the pages content and structure. 

It is many Low or No Code Website hosting services that cater to this customer segment. We often see that when the page is visited infrequently, the first load time may be very high. This is usually because the host have to spin up the instance first. A different key problem with many of these, is that they have low - but annoying - operational cost. From a business point of view, the time saving of these services offer more than offsets the cost, but they may not be a good choice for projects with limited financial budgets, but high time budgets (free labor).

## Horizon 1 - Introduction
The CMTr company web site was a hacked together thing without much specified requirements and solutions. This worked in the initial phase, but as the solution has grow it's getting more difficult to manage and build out. In order to assure that the solutions does meet the business objective, it's been decided that the solutions should be developed as a product with documented objectives.

## Objective
* The primary objective of this horizon is to provide the business with a self managed real world use case utilizing DevOps Principles in the Application Development and Management of a system.  
* The secondary objective of this project is to provide the system owner with a Continuous Integration and Continuous Deployment Pipeline - and accompanying Governance - to meet the systems future needs.
* The tertiary objective of this project is to provide a reference for others with hosting needs and high financial cost constraints (such as Charitable or Voluntary Organizations, NGOs, or people trying to increase the IT competency).

## Business Case

Read the full Situational Statement and Business Case [here](https://github.com/cmtr/cmtr-static-public/wiki/H1---Business-Case).

### Prioritization

The benefits of the solution is relative low with regards to user visitation and business lead generation. The focus of activities should be addressing the minimum requirements of user for web sites (i.e. that it works) and reducing the workload of it's maintenance. Thus there is no room for Technical improvements for the sake of technical improvements or experimentation. 

### Recommendation

Based on the current situational statement and the business prioritization, the following problems should be addressed (in prioritized order):
* Freeing the Tech Lead from the task of setting new content to production (i.e. automating the deployment pipeline)
* Add missing capabilities in relations to the Contact Form
* Structuring the Content to enable the Content Creator to do more and allow for reusable content (i.e. reducing coupling with the public web site)