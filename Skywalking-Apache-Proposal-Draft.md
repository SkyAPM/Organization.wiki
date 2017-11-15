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
There is a strong need for an open, easy-to-use APM for helping today's DevOps people to monitor their running system, and also easy to maintain and open enough to everyone.
The skywalking has been an hot open source project in GitHub. We feel that moving it to Apache, can help us more global contributors and more popular. Also because of Apache strong governance, hope to make the skywalking release versions are more reliable. After all, this kind of monitoring system is running in Application Zone.

# Initial Goals
Our initial goals are to bring Skywalking, SkywalkingUI and the documents about them into the ASF.