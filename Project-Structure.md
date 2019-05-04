This is a work in progress specification that describes our approach and potential structure. 

As discussed on May 03, 2019, the general structure is following: 

1. Crawler stores articles in mongo DB in following format: 
    ```
    {
      "url": "<full url of page>",
      "domain": "<the website domain> e.g. elespectador.com",
      "date_modify": "2019-04-22 03:00:28",
      "date_publish": "2019-04-21 03:00:28",
      "title": "Full Title",
      "text": "Full Text, no HTML markup"
    }
    ```
2. A Python Script reads the articles between specified dates, sends them to a Kafka topic. 
3. A Spark Streaming script reads the Kafka stream, performs UDPipe Parsing on each article. The output is stored in a different column. Spark script also converts the whole article to a vector using our Doc2Vec model (trained on 5-6 days of data). Our article now becomes something like this:
    ```
    {
      "url": "<full url of page>",
      "domain": "<the website domain> e.g. elespectador.com",
      "date_modify": "2019-04-22 03:00:28",
      "date_publish": "2019-04-21 03:00:28",
      "title": "Full Title",
      "text": "Full Text, no HTML markup",
      "udpipe_raw": "<full udpipe table>",
      "udpipe": {
        "pnouns": ["n1", "n2"],
        "verbs": ["v1", "v2"]
      },
      "vector": [1, 2, 3]
    }
    ```
4. Spark streaming script writes the output to another Kafka stream. 
5. A Spark/Python script reads this stream, performs deduplication by comparing Doc2Vec vectors and UDParse output. 
6. The script performing deduplication compares current article to each article for the day and adds duplicates to a list. This list is added to each of the articles as other columns (along with score?). The final document is directly written to Mongo DB from Spark. The final document to write to Mongo DB looks like this: 
    ```
    {
      "url": "<full url of page>",
      "domain": "<the website domain> e.g. elespectador.com",
      "date_modify": "2019-04-22 03:00:28",
      "date_publish": "2019-04-21 03:00:28",
      "title": "Full Title",
      "text": "Full Text, no HTML markup",
      "udpipe_raw": "<full udpipe table>",
      "udpipe": {
        "pnouns": ["n1", "n2"],
        "verbs": ["v1", "v2"]
      },
      "vector": [1, 2, 3],
      "duplicates": {
        "<full url of duplicate>": ["<doc2vec similarityscore>", "<udpipe similarity score>"]
      }
    }
    ```