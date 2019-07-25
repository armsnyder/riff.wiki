![](https://i.imgur.com/gLE8krM.png)

# Mobile App

The client application can be a mobile application or web application, capable of browsing artists and visualizing the connections between artists.

# Gateway

The Gateway is a web service which handles all web requests from the mobile app.
* Text autocompletion for artist name
* Display n-deep graph beginning with artist x

# Graph

The Graph Service maintains directional relationships between artists. It has APIs to update and retrieve these relationships.

# Artists

The Artists Service maintains a catalogue of all musical artists that the application as a whole is aware of. It has APIs to upsert artists and to search for artists by name and resolve artists to their unique ID.

# Scrape Worker

The Scrape Worker is responsible for parsing text and discovering connections between artists. It then makes API calls to Graph and Artists services to update their data based on discovered connections.

A worker queue model is used to allow the web scraping to operate in the background and to be scalable. Workers fetch new messages from the queue after processing an article, and they may also enqueue additional articles to be analyzed.