---
layout: post
title: "Walk on the web flow 20230704"
date: 2023-07-04
tags : Java Metrics Nushell Shell Amazon Corretto Jvm Cliffclick Stackoverflow Survey Records Briangoetz Nullability 12factor Spring Openai Chatgpt Crab Rust Memorymodel Jsr133 Histograms Responsetime Optimise Cpu Streams Garbagecollector Latency Virtualthread Http Grpc Kata Maven Distributedfilesystem Computerscience Webflowwalk
---

## Architecture  

Design document on nullability and value types (Brian Goetz)     
* [https://mail.openjdk.org/pipermail/valhalla-spec-observers/2023-May/002243.html](https://mail.openjdk.org/pipermail/valhalla-spec-observers/2023-May/002243.html) · [archive](https://web.archive.org/web/20230612115824/https://mail.openjdk.org/pipermail/valhalla-spec-observers/2023-May/002243.html)    

Streams design on Java (and what is missing)     
* [https://cr.openjdk.org/](https://cr.openjdk.org/) · [archive](https://web.archive.org/web/20261212063706/https://cr.openjdk.org/)~vklang/Gatherers.html     


A classical, The JSR-133 Cookbook for Compiler Writers     
* [https://gee.cs.oswego.edu/dl/jmm/cookbook.html](https://gee.cs.oswego.edu/dl/jmm/cookbook.html) · [archive](https://web.archive.org/web/20230603160332/https://gee.cs.oswego.edu/dl/jmm/cookbook.html)    

12 factor app revisited     
* [https://architecturenotes.co/12-factor-app-revisited/](https://architecturenotes.co/12-factor-app-revisited/) *(moved)* · [archive](https://web.archive.org/web/20230609075122/https://architecturenotes.co/12-factor-app-revisited/)     

ChatGPT, openAI SpringBoot starter    
* [https://github.com/linux-china/chatgpt-spring-boot-starter](https://github.com/linux-china/chatgpt-spring-boot-starter) · [archive](https://web.archive.org/web/20230623091005/https://github.com/linux-china/chatgpt-spring-boot-starter)    
* [https://spring.io/blog/2023/07/02/building-intelligent-spring-apps-with-azure-openai](https://spring.io/blog/2023/07/02/building-intelligent-spring-apps-with-azure-openai) · [archive](https://web.archive.org/web/20230715215105/https://spring.io/blog/2023/07/02/building-intelligent-spring-apps-with-azure-openai)     

Spring, cloud manage Zip      
* [https://dzone.com/articles/spring-download-zip-file-extract-and-save-to-cloud-storage](https://dzone.com/articles/spring-download-zip-file-extract-and-save-to-cloud-storage) · [archive](https://web.archive.org/web/20230703211440/https://dzone.com/articles/spring-download-zip-file-extract-and-save-to-cloud-storage)     

http and gRPC     
* [https://medium.com/@aditya.barik32/understanding-http-and-grpc-928515095f4a](https://medium.com/@aditya.barik32/understanding-http-and-grpc-928515095f4a) · [archive](https://web.archive.org/web/20230710165507/https://medium.com/@aditya.barik32/understanding-http-and-grpc-928515095f4a)     

All you need to know about distributed file system     
* [https://rongstudio.medium.com/all-you-need-to-know-about-distributed-file-system-80e30468e2f9](https://rongstudio.medium.com/all-you-need-to-know-about-distributed-file-system-80e30468e2f9) · [archive](https://web.archive.org/web/20261212063741/https://rongstudio.medium.com/all-you-need-to-know-about-distributed-file-system-80e30468e2f9)     

## Dev   

Metrics to collect to analyze java apps     
* [https://blog.gceasy.io/2023/06/14/16-artifacts-to-capture-when-your-container-application-is-in-trouble-devopscon/](https://blog.gceasy.io/2023/06/14/16-artifacts-to-capture-when-your-container-application-is-in-trouble-devopscon/) *(moved)* · [archive](https://web.archive.org/web/20230928204310/https://blog.gceasy.io/2023/06/14/16-artifacts-to-capture-when-your-container-application-is-in-trouble-devopscon/)      

Amazon Corretto usage    
* [https://www.infoworld.com/article/3694513/amazon-corretto-java-17-adoption-soar-new-relic-reports.html](https://www.infoworld.com/article/3694513/amazon-corretto-java-17-adoption-soar-new-relic-reports.html) *(moved)* · [archive](https://web.archive.org/web/20230531164652/https://www.infoworld.com/article/3694513/amazon-corretto-java-17-adoption-soar-new-relic-reports.html)    

An old one but still interesting, Cliff Click about JVM     
* [https://www.youtube.com/watch?v=-vizTDSz8NU](https://www.youtube.com/watch?v=-vizTDSz8NU) · [archive](https://web.archive.org/web/20220330065357/https://www.youtube.com/watch?v=-vizTDSz8NU)

Java Records   
* [https://www.infoq.com/articles/exploring-java-records/](https://www.infoq.com/articles/exploring-java-records/) · [archive](https://web.archive.org/web/20230624041737/https://www.infoq.com/articles/exploring-java-records/)    

Java Volatile  
* [https://alexn.org/blog/2023/06/19/java-volatiles/](https://alexn.org/blog/2023/06/19/java-volatiles/) · [archive](https://web.archive.org/web/20230628170901/https://alexn.org/blog/2023/06/19/java-volatiles/)    

Optimise CPU    
* [https://foojay.io/today/how-to-optimise-cpu-performance-through-isolation-and-system-tuning/](https://foojay.io/today/how-to-optimise-cpu-performance-through-isolation-and-system-tuning/) · [archive](https://web.archive.org/web/20230629100031/https://foojay.io/today/how-to-optimise-cpu-performance-through-isolation-and-system-tuning/)     

Histograms response time slides     
* [https://github.com/adrianco/slides/blob/master/Monitorama%20Histograms.pdf](https://github.com/adrianco/slides/blob/master/Monitorama%20Histograms.pdf) · [archive](https://web.archive.org/web/20230910205938/https://github.com/adrianco/slides/blob/master/Monitorama%20Histograms.pdf)    

GC and Latency      
* [https://www.javaspecialists.eu/archive/Issue310-Garbage-Collection-and-P99-Latency.html](https://www.javaspecialists.eu/archive/Issue310-Garbage-Collection-and-P99-Latency.html) · [archive](https://web.archive.org/web/20230630005813/https://www.javaspecialists.eu/archive/Issue310-Garbage-Collection-and-P99-Latency.html)    

Introduction and pitfalls of Java's new concurrency model (Virtualthread) by David Vlijmincx    
* [https://www.youtube.com/watch?v=UjzLaVI87mA](https://www.youtube.com/watch?v=UjzLaVI87mA) · [archive](https://web.archive.org/web/20230606211529/https://www.youtube.com/watch?v=UjzLaVI87mA)     

Some java kata    
* Java Spring Kata : [https://github.com/BNYMellon/spring-kata](https://github.com/BNYMellon/spring-kata) · [archive](https://web.archive.org/web/20220602042109/https://github.com/BNYMellon/spring-kata)    
* Java Kata : [https://github.com/BNYMellon/CodeKatas](https://github.com/BNYMellon/CodeKatas) · [archive](https://web.archive.org/web/20180617150821/https://github.com/BNYMellon/CodeKatas)     

## Tool   

Tool NuShell    
* [https://www.nushell.sh/](https://www.nushell.sh/) · [archive](https://web.archive.org/web/20230703124823/https://www.nushell.sh/)     

Tool using maven efficiently    
* [https://blog.sebastian-daschner.com/entries/efficient-maven-usage](https://blog.sebastian-daschner.com/entries/efficient-maven-usage) · [archive](https://web.archive.org/web/20230630091036/https://blog.sebastian-daschner.com/entries/efficient-maven-usage)    

## Various

Stackoverflow survey    
* [https://stackoverflow.blog/2023/06/13/developer-survey-results-are-in/](https://stackoverflow.blog/2023/06/13/developer-survey-results-are-in/) · [archive](https://web.archive.org/web/20230630223253/https://stackoverflow.blog/2023/06/13/developer-survey-results-are-in/)    

ChatGPT perspectives     
* [https://blog.octo.com/chatgpt-letape-0-de-lautomatisation-et-des-gains-de-productivite/](https://blog.octo.com/chatgpt-letape-0-de-lautomatisation-et-des-gains-de-productivite/) *(moved)* · [archive](https://web.archive.org/web/20230929233449/https://blog.octo.com/chatgpt-letape-0-de-lautomatisation-et-des-gains-de-productivite/)     

Crab, Rust fork     
* [https://github.com/crablang/crab](https://github.com/crablang/crab) · [archive](https://web.archive.org/web/20230629171101/https://github.com/crablang/crab)    
* [https://crablang.org/](https://crablang.org/) · [archive](https://web.archive.org/web/20230629165709/https://crablang.org/)   

Resources for distributed computer science     
* [https://medium.com/@devgrowth/best-resources-for-programmers-to-build-solid-computer-science-foundations-v-distributed-systems-ed3ac6bb17](https://medium.com/@devgrowth/best-resources-for-programmers-to-build-solid-computer-science-foundations-v-distributed-systems-ed3ac6bb17) · [archive](https://web.archive.org/web/20230702210855/https://medium.com/@devgrowth/best-resources-for-programmers-to-build-solid-computer-science-foundations-v-distributed-systems-ed3ac6bb17)    
