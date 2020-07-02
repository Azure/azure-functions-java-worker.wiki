Following dependencies are included in the class path. If your function app has dependency on any of the following libraries, version loaded by the worker takes precedence over function's lib folder for java 8

```
animal-sniffer-annotations-1.17.jar
annotations-4.1.1.4.jar
checker-qual-2.5.2.jar
commons-cli-1.4.jar
commons-lang3-3.9.jar
error_prone_annotations-2.3.2.jar
grpc-context-1.20.0.jar
grpc-core-1.20.0.jar
grpc-netty-1.20.0.jar
grpc-protobuf-1.20.0.jar
grpc-protobuf-lite-1.20.0.jar
grpc-stub-1.20.0.jar
gson-2.8.5.jar
guava-26.0-jre.jar
j2objc-annotations-1.1.jar
javax.annotation-api-1.3.2.jar
jna-5.3.0.jar
jna-platform-5.3.0.jar
jsr305-3.0.2.jar
netty-buffer-4.1.34.Final.jar
netty-codec-4.1.34.Final.jar
netty-codec-http-4.1.30.Final.jar
netty-codec-http2-4.1.34.Final.jar
netty-codec-socks-4.1.30.Final.jar
netty-common-4.1.34.Final.jar
netty-handler-4.1.30.Final.jar
netty-handler-proxy-4.1.30.Final.jar
netty-resolver-4.1.30.Final.jar
netty-transport-4.1.30.Final.jar
opencensus-api-0.19.2.jar
opencensus-contrib-grpc-metrics-0.19.2.jar
proto-google-common-protos-1.12.0.jar
protobuf-java-3.7.1.jar
```

From java azure function release after 1.7.1 please refer to https://github.com/Azure/azure-functions-java-worker/issues/381