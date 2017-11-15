_Follow the Apache guide: [Guide :: A Guide To Proposal Creation](https://incubator.apache.org/guides/proposal.html)._

# Abstract 
Skywalking is an APM(application performance monitor), specially for mircro-service, Cloud Native and container-based architecture system. Also known as a distributed tracing system. It provides an automatic way to instrument application, which means don't need to change any source codes of the target application; and an collector with an very high efficiency streaming module.

# Proposal
The goal of this proposal is to bring the existing [Skywalking](https://github.com/OpenSkywalking/skywalking) codebase and existing developers into the Apache Software Foundation (ASF) in order to build a global, diverse and self-governed open source community in APM field. 

This project started in Open Source on GitHub about more than 2 years ago. Beginning with a small SDK and collector. So far the [OpenSkywalking](https://github.com/OpenSkywalking/Organization) governs the project through the PMC, Committer Team. The Major contributors are from **Huawei DevCloud Team, Tydic, Oneapm(APM vendor),  Alibaba Group, dangdang.com and cloudwise(APM vendor)**. 

OpenSkywalking is submitting this proposal to donate the Skywalking sources code and  associated artifacts (documentation, web site content, wiki, etc.) to the Apache Software Foundation Incubator under the Apache License, Version 2.0 and is asking Incubator PMC to establish an open source community. These artifacts are currently available on GitHub at https://github.com/OpenSkywalking and include:
* Skywalking: The java sniffer(agent) for collecting data, and collector for analysing and persistence.
* Skywalking-UI: The web UI for skywalking APM

# Background
Mircro-service, Cloud Native and container-based architecture system are becoming more and more popular, so the traditional monitoring, like application loggings, can provide less information because of the distributed isolates the relations. Based on the [Google Dapper paper](https://research.google.com/pubs/pub36356.html), many tracing systems born. OpenSkywalking decided to make the Skywalking is based on tracing, but not just tracing, it does more about reducing the sniffer(agent) cost, analysis and visualization. 

# Rationale
Skywalking includes these primary parts:
1. Provide an anto-instrument sniffer, which is based on Javaagent and collects events and traces happend inside JVM, with a little CPU/Memory cost.
1. An extendable `tracing data protocol suit` with gRPC and HTTP implementations, is compatible for other language agent or SDK. 
1. Provide Collector, which accepts the `tracing data protocol suit`, and does the analysis and aggregation inside for detecting the relationships among applications and services, generating the metrics, and altering.
1. Provided our own UI, which visualizes the topological graph of related applications and services, trace stack, metrics and alerting.

Also, Skywalking team is passionate about community cooperations. Skywalking is a supported tracer and member of [OpenTracing](http://opentracing.io). Also we take part in the [TraceContext Specs](https://github.com/TraceContext/tracecontext-spec), which is about `tracing context propagation format`. The founder of the project, Wu Sheng, is the member of these organizations, 

There is a strong need for an open, easy-to-use APM for helping today's DevOps people to monitor their running system, and also easy to maintain and open enough to everyone.
The skywalking has been an hot open source project in GitHub. We feel that moving it to Apache, can help us more global contributors and more popular. Also because of Apache strong governance, hope to make the skywalking release versions are more reliable. After all, this kind of monitoring system is running in Application Zone.

# Initial Goals
Our initial goals are to bring Skywalking into the ASF. The most important things are following ASF's governance module, and integrating with Apache development process. Also move the existing codebase to Apache.

# Current Status
## Meritocracy
Skywalking was originally created by [Wu Sheng 吴晟](https://github.com/wu-sheng) in May 2015, and opened in GitHub in 08/11 2015. The project now has committers and users from many companies. The newer committers of the project are guided by the existed PMC and Committer Team members, by reviewing and discussing with them. When they are ready, PMC will start a vote to promote him/her to become a member of PMC and Committer Team.
Also after I joined Huawei in this year, Huawei DevCloud decided to contribute and support the project. So I personally teach the interested developers, and help them to join the community fast. So we set `Huawei Devcloud Contributor Team` for team.
We are welcome and spend a lot of energy to help them.

## Community
OpenSkwaylking is supported by 5 companies: Huawei, shurenyun.com, dangdang.com, tydic, nutz.cn , which are both contributing to the project and also used it in product, also provide many important feedback and feedbacks from their actual scenarios.
The contributors, who can provide employer informantions, are from **Huawei DevCloud Team, Tydic, Oneapm(APM vendor),  Alibaba Group, dangdang.com and cloudwise(APM vendor), jd.com, cig.cn, hecom.cn, www.suixingpay.com**.

## Core Developers
The core developers are a diverse group of experienced open source developers and team leaders.
* [PMC members](https://github.com/OpenSkywalking/Organization/blob/master/README.md#project-management-committee-pmc)
* [Committer Team members](https://github.com/OpenSkywalking/Organization/blob/master/README.md#committer-team)

## Known Risks
The project is well known in global tracing and APM field. Just the contributors, committers and confirmed product use cases are all from China. I am not sure this is a risk, but definitely a challenge to us.

## Orphaned products
The contributors and community cooperation brings the project from a small concept into a real APM system. So far, many companies, e.g. Huawei DevCloud, dangdang.com, tydic, jd.com, have their own independency contribute team for Skywalking. So this is not risk of any signs of orphaned or abandoned code.

## Inexperience with Open Source
The founder of the project, Wu Sheng, is an open source lover. He contributed for these open source projects(not all): OpenTracing-Specification, OpenTracing-Java, Motan, Hprose, OpenTracing specification-zh, apache/incubator-rocketmq, since 2014.

Gao Hongtao, our committer team member, is the major maintainer of [sharding-jdbc](https://github.com/shardingjdbc/sharding-jdbc) and [elastic-job](https://github.com/elasticjob/elastic-job) since 2014.

The project are following these two experienced open source people's guidance.

## Homogenous Developers
The confirmed contributors list: https://github.com/OpenSkywalking/Organization/blob/master/README.md#contributors. I mentioned this before in [Community](#community) section.

## Reliance on Salaried Developers
Most members of the PMC and Committer Team, are paid by their employer(Huawei, Tydic, dangdang.com and OneAPM) to contribute to this project. Many of them have already changed the employers, including the founder himself, someone has changed more than once, but the contributions are never stopped. Skywalking and this distributed tracing field are very attractive, keeping contributions is also the important principle for OpenSkwaylking team to promote a contributor to our core team.

## Relationships with Other Apache Products
Not related with other Apache products directly.


