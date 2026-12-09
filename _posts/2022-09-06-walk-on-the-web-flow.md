---
layout: post
title: "Walk on the web flow 20220906"
date: 2022-09-06
tags : Maven Testcontainer Springboot Java Loom Amber Stream Collection Opensource Git Kalix Serverless Jvm Hash Velox Generics Covariance Contravariance Ratelimiter Throttling Newsql Jit Devops Microsoft Webflowwalk
---

## Architecture  

Basic design on API rate limiter : [https://medium.com/geekculture/system-design-basics-rate-limiter-351c09a57d14](https://medium.com/geekculture/system-design-basics-rate-limiter-351c09a57d14) · [archive](https://web.archive.org/web/20220705230132/https://medium.com/geekculture/system-design-basics-rate-limiter-351c09a57d14)   

NewSQL, history, design and definition : [https://blog-leanxcale.medium.com/newsql-databases-4c2ced7d4a50](https://blog-leanxcale.medium.com/newsql-databases-4c2ced7d4a50) · [archive](https://web.archive.org/web/20250128021555/https://blog-leanxcale.medium.com/newsql-databases-4c2ced7d4a50)   

## Dev   

HashTable technique Separate Chaining vs Open Addressing : [https://www.andreinc.net/2021/11/08/a-tale-of-java-hash-tables](https://www.andreinc.net/2021/11/08/a-tale-of-java-hash-tables) · [archive](https://web.archive.org/web/20220527063134/https://www.andreinc.net/2021/11/08/a-tale-of-java-hash-tables)    

From Amber to loom, Java evolution : [https://www.youtube.com/watch?v=EVZnk1ZyYeQ](https://www.youtube.com/watch?v=EVZnk1ZyYeQ) · [archive](https://web.archive.org/web/20220527221522/https://www.youtube.com/watch?v=EVZnk1ZyYeQ)    

Compare Java collection and Stream : [https://www.infoq.com/articles/java-collections-streams](https://www.infoq.com/articles/java-collections-streams) · [archive](https://web.archive.org/web/20220831225936/https://www.infoq.com/articles/java-collections-streams)    

Java JVM perspectives : [https://www.infoq.com/articles/james-ward-java-jvm-languages/](https://www.infoq.com/articles/james-ward-java-jvm-languages/) · [archive](https://web.archive.org/web/20220831130047/https://www.infoq.com/articles/james-ward-java-jvm-languages/)    

Covariance and contravariance in Java  :
* Definition [https://cavat.website/poo/docs/variance/definition/](https://cavat.website/poo/docs/variance/definition/) *(offline, no archive)* and [https://medium.com/@yuhuan/covariance-and-contravariance-in-java-6d9bfb7f6b8e](https://medium.com/@yuhuan/covariance-and-contravariance-in-java-6d9bfb7f6b8e) · [archive](https://web.archive.org/web/20211128221519/https://medium.com/@yuhuan/covariance-and-contravariance-in-java-6d9bfb7f6b8e)
* Java evolution (not achieved) about it : [https://openjdk.org/jeps/300](https://openjdk.org/jeps/300) · [archive](https://web.archive.org/web/20220704120434/https://openjdk.org/jeps/300) and [https://www.royvanrijn.com/blog/2016/12/three-new-jeps/](https://www.royvanrijn.com/blog/2016/12/three-new-jeps/) · [archive](https://web.archive.org/web/20220522142142/https://www.royvanrijn.com/blog/2016/12/three-new-jeps/)   
* Three article series about it applied to generics
   * [https://medium.com/omnius/wildcards-in-java-generics-part-1-3-dd2ce5b0e59a](https://medium.com/omnius/wildcards-in-java-generics-part-1-3-dd2ce5b0e59a) · [archive](https://web.archive.org/web/20190723064045/https://medium.com/omnius/wildcards-in-java-generics-part-1-3-dd2ce5b0e59a)   
   * [https://medium.com/omnius/covariance-in-java-return-types-part-2-3-a5bf1d9c63fa](https://medium.com/omnius/covariance-in-java-return-types-part-2-3-a5bf1d9c63fa) · [archive](https://web.archive.org/web/20250822113426/https://medium.com/omnius/covariance-in-java-return-types-part-2-3-a5bf1d9c63fa)   
   * [https://medium.com/omnius/wildcards-in-java-generics-part-3-3-8f7f5ebea1a5](https://medium.com/omnius/wildcards-in-java-generics-part-3-3-8f7f5ebea1a5) · [archive](https://web.archive.org/web/20220608214457/https://medium.com/omnius/wildcards-in-java-generics-part-3-3-8f7f5ebea1a5)   

Understanding JIT Optimizations by Decompilation : [https://www.infoq.com/presentations/jit-optimize-decompile-shopify/](https://www.infoq.com/presentations/jit-optimize-decompile-shopify/) · [archive](https://web.archive.org/web/20220904191451/https://www.infoq.com/presentations/jit-optimize-decompile-shopify/)

## Tool   

Tool to benchmark CLI tools : [https://github.com/sharkdp/hyperfine](https://github.com/sharkdp/hyperfine) · [archive](https://web.archive.org/web/20220904050336/https://github.com/sharkdp/hyperfine)    

Some maven :
* The apache Maven survival guide : [https://www.youtube.com/watch?v=RI-xanJMVIo](https://www.youtube.com/watch?v=RI-xanJMVIo) · [archive](https://web.archive.org/web/20220918193519/https://www.youtube.com/watch?v=RI-xanJMVIo)    
* Reproducible build : [https://github.com/jvm-repo-rebuild/reproducible-central](https://github.com/jvm-repo-rebuild/reproducible-central) · [archive](https://web.archive.org/web/20220903052318/https://github.com/jvm-repo-rebuild/reproducible-central)    

Spring Boot and Testcontainer : [https://www.youtube.com/watch?v=1PUshxvTbAc](https://www.youtube.com/watch?v=1PUshxvTbAc) · [archive](https://web.archive.org/web/20220120132742/https://www.youtube.com/watch?v=1PUshxvTbAc)   

Git internal : [https://github.blog/2022-08-29-gits-database-internals-i-packed-object-store/](https://github.blog/2022-08-29-gits-database-internals-i-packed-object-store/) *(moved)* · [archive](https://web.archive.org/web/20220904145956/https://github.blog/2022-08-29-gits-database-internals-i-packed-object-store/)    

Kalix Platform-as-a-Service (PaaS) that combines an API-first, database-less programming model with a serverless runtime : [https://docs.kalix.io/index.html](https://docs.kalix.io/index.html) · [archive](https://web.archive.org/web/20220628001350/https://docs.kalix.io/index.html)   

New analytics engine Velox : [https://engineering.fb.com/2022/08/31/open-source/velox/](https://engineering.fb.com/2022/08/31/open-source/velox/) *(offline)* · [archive](https://web.archive.org/web/20220906235547/https://engineering.fb.com/2022/08/31/open-source/velox/)   

## Various   

Compute criticality score on open source project : [https://github.com/ossf/criticality_score](https://github.com/ossf/criticality_score) · [archive](https://web.archive.org/web/20220701200644/https://github.com/ossf/criticality_score)   

Microsoft and Java history : [https://techcommunity.microsoft.com/t5/azure-developer-community-blog/microsoft-is-committed-to-the-success-of-java-developers/ba-p/3612306](https://techcommunity.microsoft.com/t5/azure-developer-community-blog/microsoft-is-committed-to-the-success-of-java-developers/ba-p/3612306) · [archive](https://web.archive.org/web/20220831164548/https://techcommunity.microsoft.com/t5/azure-developer-community-blog/microsoft-is-committed-to-the-success-of-java-developers/ba-p/3612306)   

Career : 
* Roadmap for architects : [https://github.com/stemmlerjs/software-design-and-architecture-roadmap](https://github.com/stemmlerjs/software-design-and-architecture-roadmap) · [archive](https://web.archive.org/web/20220506163342/https://github.com/stemmlerjs/software-design-and-architecture-roadmap)      
* Roadmap for Devops : [https://github.com/Vrashabh-Sontakke/Complete_DevOps_Roadmap_2022](https://github.com/Vrashabh-Sontakke/Complete_DevOps_Roadmap_2022) *(moved)* · [archive](https://web.archive.org/web/20220722161041/https://github.com/Vrashabh-Sontakke/Complete_DevOps_Roadmap_2022)    
