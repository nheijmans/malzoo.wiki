# API
The easiest way to submit samples for analysis to malzoo is by using the API. The API can be enabled and configured in the configuration file and is set by default on localhost and port 1338. Once malzoo is started and the API supplier is running, samples can be added.

To test if the API is working correctly, run ```curl -X GET http://localhost:1338/test``` in a shell, replacing the address and port with the configured values. If successful, this should return ```test successful!```

To submit a sample to the analysis queue, run ```curl -X POST -F file=@/path/to/sample http://localhost:1338/file/add```

If a sample needs a different tag then the one defined in the configuration file, run ```curl -X POST -F file=@/path/to/sample -F tag=yourtaghere http://localhost:1338/file/add```

A sample is submitted successfully if the above commands return ```File submitted for analysis!```

# Directory monitoring

# Mailbox (IMAP)