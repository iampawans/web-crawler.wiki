Welcome to the web-crawler wiki!

```
     +-------------+       +-------------------+       +---------------------+
     |             |       |                   |       |                     |
     |  API Client +<----->+   API Gateway      +<----->+  Auth Service       |
     |             |       |  (JWT Validation)  |       |  (Token Provider)   |
     +-------------+       +---------+---------+       +----------+----------+
                                       |                           |
                                       v                           |
                     +------------------------+                   |
                     |   Crawl Service         |                   |
                     | (Concurrent Crawler)    |<------------------+
                     +-----------+------------+
                                 |
                                 v
                     +------------------------+
                     |   Data Storage Service  |
                     | (MongoDB / File Writer) |
                     +------------------------+
```
