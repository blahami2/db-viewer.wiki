## `DockerRule` `IllegalStateException`
### Discovery
- this happens with Docker for Windows
```
java.lang.IllegalStateException: com.spotify.docker.client.exceptions.DockerException: java.util.concurrent.ExecutionException: javax.ws.rs.ProcessingException: org.apache.http.conn.HttpHostConnectException: Connect to localhost:2375 [localhost/127.0.0.1, localhost/0:0:0:0:0:0:0:1] failed: Connection refused: connect
...
```
## Fix
- go to `Settings` > `General` > tick `Expose daemon on tcp://localhost:2375 without TLS`