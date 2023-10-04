Welcome to the fetch-news-watchers wiki

System Level Architecture

            +-------------------+
            |   User Interface  |
            |   (Micro Frontend)| 
            +-------------------+
                |
                | Upstream
                v
         +-------------------+
         |   Application     |
         |   Logic           |
         +-------------------+
                |
                | Upstream
                v
         +-------------------+
         |   Node.js Server  |
         |   +---------------+
         |   |   Authentication|
         |   |   & Authorization|
         |   +---------------+
         +-------------------+
                |
                | Upstream
                v
         +-------------------+
         |   Streaming       |
         |   Platform        |
         +-------------------+
                |
                | Upstream
                v
         +-------------------+
         |   Data Processing  |         
         |   Pipeline 1       |---------> +-------------------+
         +-------------------+             |   Data Warehouse  |
                |                        +-------------------+
                |                                 | Downstream
                v                                 |
         +-------------------+ Downstream         |
         |   Data Processing  |                    |
         |   Pipeline 2       |--------------------|
         +-------------------+ 
                |
                | Downstream
                v
         +-------------------+
         |   Operational      |
         |   Analytics        |
         +-------------------+
                |
                | Downstream
                v
         +-------------------+
         |   Batch Processing |
         |   (Microservice)  |
         +-------------------+
                |
                | Downstream
                v
         +-------------------+
         |   Database        |
         |   +---------------+
         |   |   Authentication|
         |   |   & Authorization|
         |   +---------------+
         +-------------------+

