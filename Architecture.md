# Client
The client can access web MPAi through [https://mpai-speak.uoa.auckland.ac.nz](https://mpai-speak.uoa.auckland.ac.nz) from within the university network. 

This solution is currently compatible with the following browsers:
* Google Chrome
* Mozilla Firefox
* Opera
* Chrome for Android

# Server
The website is hosted on a Windows Server 2012 R2 at the University of Auckland. It can be accessed via Remote Desktop Connection at the address the website can be accessed at.

## HTK Engine
The speech analyser is an HTK-based Hidden Markov Model engine that was trained on a set of over 4,500 recordings. This code is run programmatically on the server on a command line opened by MPAi.

## SQLite Database
The database stores the following entities in an SQLite database:
* User
* Score
* Word
* Recording