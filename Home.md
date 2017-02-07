# User Guide

The wiki section of this repository will provide instructions on how to set up and develop against the BuaBook API Interface. 

## Introduction

We have released the BuaBook API Interface for use by anyone wanting to programmatically trade with the markets provided on our website, [BuaBook](www.buabook.com).

The application manages the communication between the BuaBook API and itself, handling session management (login and keep-alive) and providing a simplified API based on bi-directional WebSocket communication.

## Quick Start

* Visit the [releases](https://github.com/BuaBook/buabook-api-interface/releases) page to download the current version
* [Download the configuration file](https://raw.githubusercontent.com/BuaBook/buabook-api-interface/master/src/main/resources/api-interface.DEV.properties) for development and add your BuaBook user name and password
* [Start the application](https://github.com/BuaBook/buabook-api-interface/wiki/Building-and-Running#running)

## Application Requirements

To use the BuaBook API Interface, you need:

* JVM version 8 or greater (we use Oracle's)
* HTTPS and WebSocket connectivity to the BuaBook API as defined in the [BuaBook API documentation](http://buabook-api-documentation.s3-website-eu-west-1.amazonaws.com/)
* Bi-directional WebSocket Text Message communication with support for stringified JSON
* A BuaBook DEV / UAT / PROD account with "direct API access". See the [Request Access to BuaBook API](https://github.com/BuaBook/buabook-api-interface/wiki/Request-Access-to-BuaBook-API) page for more information.