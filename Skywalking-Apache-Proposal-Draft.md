_Follow the Apache guide: [Guide :: A Guide To Proposal Creation](https://incubator.apache.org/guides/proposal.html)._

# Abstract 
Skywalking is an APM(application performance monitor), specially for mircro-service, Cloud Native and container-based architecture system. Also known as a distributed tracing system. Skywalking includes these primary parts:
1. Provide an anto-instrument sniffer, which is based on Javaagent and collects events and traces happend inside JVM, with a little CPU/Memory cost.
1. An extendable `tracing data protocol suit` with gRPC and HTTP implementations, is compatible for other language agent or SDK. 
1. Provide Collector, which accepts the `tracing data protocol suit`, and does the analysis and aggregation inside for detecting the relationships among applications and services, generating the metrics, and altering.
1. Provided our own UI, which visualizes the topological graph of related applications and services, trace stack, metrics and alerting.

Also, Skywalking team is passionate about community cooperations. Skywalking is a supported tracer and member of [OpenTracing](http://opentracing.io). Also we take part in the [TraceContext Specs](https://github.com/TraceContext/tracecontext-spec), which is about `tracing context propagation format`.