# Client
The client can access web MPAi through [https://mpai-speak.uoa.auckland.ac.nz](https://mpai-speak.uoa.auckland.ac.nz) from within the university network. 

This solution is currently compatible with the following browsers:
* Google Chrome
* Mozilla Firefox
* Opera
* Chrome for Android

# Server
The website is hosted on a Windows Server 2012 R2 at the University of Auckland.

## HTK Engine
The speech analyser is a Hidden Markov Model engine that was trained on a set of over 4,500 recordings.

## SQLite Database
The database contains the following entities:
* User
* Score
* Word
* Recording