# User Guide

The wiki section of this repository will provide instructions on how to set up and develop against the BuaBook API Interface. 

## Introduction

We have released the BuaBook API Interface for use by anyone wanting to programmatically trade with the markets provided on our website, [BuaBook](www.buabook.com).

The application manages the communication between the BuaBook API and itself, handling session management (login and keep-alive) and providing a simplified API based on bi-directional WebSocket communication.

## Quick Start

* Visit the [releases](https://github.com/BuaBook/buabook-api-interface/releases) page to download the current version
* Download the configuration file for development and add your BuaBook user name and password
* [Start the application](https://github.com/BuaBook/buabook-api-interface/wiki/Building-and-Running#running)

## Application Requirements

To use the BuaBook API Interface, you need:

* JVM version 8 or greater (we use Oracle's)
* HTTPS and WebSocket connectivity to the BuaBook API as defined in the [BuaBook API documentation](http://buabook-api-documentation.s3-website-eu-west-1.amazonaws.com/)
* Bi-directional WebSocket Text Message communication with support for stringified JSON
* A BuaBook DEV / UAT / PROD account with "direct API access". See the [Request Access to BuaBook API](https://github.com/BuaBook/buabook-api-interface/wiki/Request-Access-to-BuaBook-API) page for more information.

## Communicating with the Application

WebSockets are used to communicate with the Interface. Messages between the client and the Interface must be in JSON. Description of the JSON format can be found on the [Command and Response Message Formats](https://github.com/BuaBook/buabook-api-interface/wiki/Command-and-Response-Message-Formats) page.

The following describes a simplified interaction with the Interface, along with the response types of the messages received by a client:

* Open connection to Interface
* Connection accepted and [initial snapshot of messages](https://github.com/BuaBook/buabook-api-interface/wiki/Initial-Update-Messages) sent to client
    * `INITIAL_UPDATE`
* Send command message
* Requests sent to BuaBook API
    * `REQUEST_SENT`
* Response received from BuaBook API
    * `RESPONSE` if successful
    * `RESPONSE_ERROR` if failure
* Live updates from BuaBook API received throughout while WebSocket is open
    * `UPDATE`