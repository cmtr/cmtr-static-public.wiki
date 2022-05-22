# Introduction

Having a Public Website is a minimum requirement for most Companies and Enterprises (and some people). One characteristic of these sites is that they do not experience much traffic, but still have to provide the user the experience they are used to from bigger web sites. This means high availability and low latency. Another characteristic of these sites is that the content is rarely changed once created, and when changed, only by a few people with high knowledge about the pages content and structure. 

It is many Low or No Code Website hosting services that cater to this customer segment. We often see that when the page is visited infrequently, the first load time may be very high. This is usually because the host have to spin up the instance first. A different key problem with many of these, is that they have low - but annoying - operational cost. From a business point of view, the time saving of these services offer more than offsets the cost, but they may not be a good choice for projects with limited financial budgets, but high time budgets (free labour). 

## Background

According to the [6 Pillars of the AWS Well Architected Framework](https://aws.amazon.com/blogs/apn/the-6-pillars-of-the-aws-well-architected-framework/) the CMTr Public Website is designed for Reliability and Cost Optimisation. Reliability in regards to user facing uptime and Cost Optimisation in regards to infrastructure cost (the time spent developing and maintaining it is not considered as this is hobby time).

It is currently a combination of:
* a Node Express.JS web server for rendering
* a Github Repository for Content Management 
* a Web Crawler Utility to convert the dynamic page to a flat static web service. 
* AWS S3 Static Hosting with AWS Route 53 Routing (and previously CloudFront for HTTPS)
* a bash CI/CD Pipeline to monitor applicable Github Repositories for changes and push to production.
  

# Project Charter
Some words here

## Project Objectives

High Level Objectives:
* The primary objective of this project is
* The secondary objective of this project is

## Scope

* Operational Excellence
*
* QA

## Responsibilities

The project only have one partisipant, but it is performed as multiple roles exist. The reasoning for this is that this is partly considered a Spike or training exercise for to be used as inspiration for other. 