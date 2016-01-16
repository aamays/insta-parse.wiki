### Welcome to the insta-parse wiki!

## Overview

This wiki covers a range of topics to serve as a primer for building data driven iOS applications with Parse. Some of the topics covered here are:

- Parse registration
- User Registration/Authentication
- Parse Querying
- Parse Relationships
- File Upload to Parse

## What is Parse?

[Parse](https://parse.com/) is a service that allows app developers to effortlessly add a backend to their apps without worrying about server setup and maintenance. With some basic setup one is able to get a database and RESTful API up and running. Additionally, it is easy to further add push notification and social integration capabilities in your app. 

[More about Parse on Quora](https://www.quora.com/What-is-Parse)

## Audience

- **NO** prior knowledge of Prase is required
- Some basic iOS development knowledge is helpful (but not required)

## Structure

- Application Design overview
 - Explain a high-level structure of the entire system including iOS application components and Parse (to put things in perspective and help visualize interaction between iOS application and Parse)
- Getting started with Parse
 - Parse Registration
 - Parse Application Creation
- Setting up Parse SDK in iOS project
 - Create Xcode project
 - Install `Parse SDK` pod
 - Setup Parse keys
- Parse User (`PFUser`)
 - User Registration (via iOS application)
 - User Login (in iOS Application)
- Parse Data Class (`PFObject`)
 - Introduction to Parse **Class** creation (in Parse UI `Core > Data > Class`)
 - Introduction Class **Column**
   - Different column types
 - Creating objects via iOS application
 - Saving objects via iOS application
- Parse Query (`PFQuery`)
 - Basic query to fetch Parse objects
 - Caching Policy
- Parse object relationship (using `Pointer` columns)
  - Creating single object reference
  - Creating multiple object reference (list of object of same type)
  - Fetching parse object referenced within another parse object
- Parse Files (`PFFile`)
 - Uploading images (via iOS application)

## Environment
- Operating System: OS X El Capitan v10.11
- Xcode v7.1/Swift 2.1
- iOS v9.1
- Parse iOS SDK 1.12.0 (from [Cocoapods](https://cocoapods.org/pods/Parse))

Devices
- iPhone 6 Simulator