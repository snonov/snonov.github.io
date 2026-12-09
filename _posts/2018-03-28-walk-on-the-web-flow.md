---
layout: post
title: "Walk on the web flow 20180328"
date: 2018-03-28
tags : Functionnal Java11 Java10 Containers Microservices Java Api Web Crdt Webflowwalk Multithreading Offheap Performance Certificate Rabbitmq Kafka Wiremock Mock Elasticsearch Aws Machinelearning Twitter Javascript
---


## Architecture

Using CRDT over Zookeeper, Etcd, Consul for service discovery   
[https://www.infoq.com/presentations/service-discovery-crdt](https://www.infoq.com/presentations/service-discovery-crdt) · [archive](https://web.archive.org/web/20190820201517/https://www.infoq.com/presentations/service-discovery-crdt)

Web tech trend   
[https://www.infoq.com/articles/web-development-trends](https://www.infoq.com/articles/web-development-trends) · [archive](https://web.archive.org/web/20190716141809/https://www.infoq.com/articles/web-development-trends)

ADE, API Development Environment   
[https://www.programmableweb.com/news/five-problems-api-development-environment-solves/sponsored-content/2018/03/27](https://www.programmableweb.com/news/five-problems-api-development-environment-solves/sponsored-content/2018/03/27) · [archive](https://web.archive.org/web/20180331080440/https://www.programmableweb.com/news/five-problems-api-development-environment-solves/sponsored-content/2018/03/27)

Java microservices and containers    
[http://www.javamagazine.mozaicreader.com/MarApr2018/Twitter#&pageSet=0&page=0&contentItem=0](http://www.javamagazine.mozaicreader.com/MarApr2018/Twitter#&pageSet=0&page=0&contentItem=0) · [archive](https://web.archive.org/web/20180405042017/http://www.javamagazine.mozaicreader.com/MarApr2018/Twitter#&pageSet=0&page=0&contentItem=0)

## Dev

Container performance analysis (Gregg Brendan)   
* [https://www.youtube.com/watch?v=bK9A5ODIgac](https://www.youtube.com/watch?v=bK9A5ODIgac) · [archive](https://web.archive.org/web/20180312104717/https://www.youtube.com/watch?v=bK9A5ODIgac)
* [https://fr.slideshare.net/brendangregg/container-performance-analysis](https://fr.slideshare.net/brendangregg/container-performance-analysis) · [archive](https://web.archive.org/web/20170426013002/https://fr.slideshare.net/brendangregg/container-performance-analysis)

Java in a world of container (what bring new versions) : JDK 9 respects cgroup memory limits, CPU constraints, let's you create custom Java runtimes    
* Slide [http://cr.openjdk.java.net/](http://cr.openjdk.java.net/) *(moved)* · [archive](https://web.archive.org/web/20180314070334/http://cr.openjdk.java.net/)~psandoz/conferences/2017-JavaOne/j1-2017-java-in-a-world-of-containers-CON4429.pdf
* Video [https://www.youtube.com/watch?v=t0HkM7g5bxA](https://www.youtube.com/watch?v=t0HkM7g5bxA) · [archive](https://web.archive.org/web/20171105121229/https://www.youtube.com/watch?v=t0HkM7g5bxA)

And Java 10 for container   
[https://mjg123.github.io/2018/01/10/Java-in-containers-jdk10.html](https://mjg123.github.io/2018/01/10/Java-in-containers-jdk10.html) *(moved)* · [archive](https://web.archive.org/web/20180123185556/https://mjg123.github.io/2018/01/10/Java-in-containers-jdk10.html)

Why is functional programming seen as the opposite of OOP rather than an addition to it?    
[https://www.quora.com/Why-is-functional-programming-seen-as-the-opposite-of-OOP-rather-than-an-addition-to-it/answer/Alan-Kay-11](https://www.quora.com/Why-is-functional-programming-seen-as-the-opposite-of-OOP-rather-than-an-addition-to-it/answer/Alan-Kay-11)

Multithreading exercice    
[http://www.yegor256.com/2018/03/27/how-to-test-thread-safety.html](http://www.yegor256.com/2018/03/27/how-to-test-thread-safety.html) · [archive](https://web.archive.org/web/20180328123423/http://www.yegor256.com/2018/03/27/how-to-test-thread-safety.html)

Java Buffer pool (also known as off heap)     
[https://www.javacodegeeks.com/2018/03/understanding-java-buffer-pool.html](https://www.javacodegeeks.com/2018/03/understanding-java-buffer-pool.html) · [archive](https://web.archive.org/web/20210924124212/https://www.javacodegeeks.com/2018/03/understanding-java-buffer-pool.html)
JVM spec Heap definition [https://docs.oracle.com/javase/specs/jvms/se10/html/jvms-2.html#jvms-2.5.3](https://docs.oracle.com/javase/specs/jvms/se10/html/jvms-2.html#jvms-2.5.3) · [archive](https://web.archive.org/web/20180707133514/https://docs.oracle.com/javase/specs/jvms/se10/html/jvms-2.html#jvms-2.5.3)

Book reference : Troubleshooting Java Performance Detecting Anti-Patterns with Open Source Tools    
[https://www.apress.com/us/book/9781484229781](https://www.apress.com/us/book/9781484229781) *(moved)* · [archive](https://web.archive.org/web/20171120163805/https://www.apress.com/us/book/9781484229781)

root CA certificates withg Java 10    
[https://dzone.com/articles/openjdk-10-now-includes-root-ca-certificates](https://dzone.com/articles/openjdk-10-now-includes-root-ca-certificates) · [archive](https://web.archive.org/web/20180331103127/https://dzone.com/articles/openjdk-10-now-includes-root-ca-certificates)

What will come with Java 11    
* [https://www.javaworld.com/article/3266372/core-java/java-11-roadmap-the-new-features-you-can-expect.html#tk.rss_all](https://www.javaworld.com/article/3266372/core-java/java-11-roadmap-the-new-features-you-can-expect.html#tk.rss_all) *(moved)* · [archive](https://web.archive.org/web/20180818045716/https://www.javaworld.com/article/3266372/core-java/java-11-roadmap-the-new-features-you-can-expect.html#tk.rss_all)
* [https://jaxenter.com/journey-jdk-11-begins-features-schedule-142717.html](https://jaxenter.com/journey-jdk-11-begins-features-schedule-142717.html) *(moved)* · [archive](https://web.archive.org/web/20201001050454/https://jaxenter.com/journey-jdk-11-begins-features-schedule-142717.html)

## Tool

RabbitMQ vs Kafka    
[http://blog.ippon.fr/2018/03/27/comparatif-rabbitmq-kafka/](http://blog.ippon.fr/2018/03/27/comparatif-rabbitmq-kafka/) · [archive](https://web.archive.org/web/20180330184243/http://blog.ippon.fr/2018/03/27/comparatif-rabbitmq-kafka/)

Wiremock : Mock your APIs for fast, robust and comprehensive testing    
[http://wiremock.org/](http://wiremock.org/) *(moved)* · [archive](https://web.archive.org/web/20180312023159/http://wiremock.org/)

Dejavu, missing UI for ElasticSearch ?    
[https://github.com/appbaseio/dejavu](https://github.com/appbaseio/dejavu) · [archive](https://web.archive.org/web/20180324212430/https://github.com/appbaseio/dejavu)

Groups.io a slack advanced ?    
[https://groups.io/](https://groups.io/) · [archive](https://web.archive.org/web/20180224035029/https://groups.io/)

AWS compartimentalization (Availability zones, S3, ...)    
[https://www.allthingsdistributed.com/2018/03/ten-years-of-aws-compartimentalization.html](https://www.allthingsdistributed.com/2018/03/ten-years-of-aws-compartimentalization.html) · [archive](https://web.archive.org/web/20180327184330/https://www.allthingsdistributed.com/2018/03/ten-years-of-aws-compartimentalization.html)

## Various

Machine learning "It’s all about machines and creating their minds"    
[https://jaxenter.com/wolfgang-henseler-ml-machines-142791.html](https://jaxenter.com/wolfgang-henseler-ml-machines-142791.html) *(moved)* · [archive](https://web.archive.org/web/20190718191303/https://jaxenter.com/wolfgang-henseler-ml-machines-142791.html)

About mastering your tools    
[https://muratbuffalo.blogspot.fr/2018/03/master-your-tools.html](https://muratbuffalo.blogspot.fr/2018/03/master-your-tools.html) · [archive](https://web.archive.org/web/20180328193106/https://muratbuffalo.blogspot.com/2018/03/master-your-tools.html)

Twitter will be the next Amazon ?    
[https://www.programmableweb.com/news/how-twitter-can-become-next-amazon/analysis/2018/03/27](https://www.programmableweb.com/news/how-twitter-can-become-next-amazon/analysis/2018/03/27) · [archive](https://web.archive.org/web/20180331075716/https://www.programmableweb.com/news/how-twitter-can-become-next-amazon/analysis/2018/03/27)

Learning Javascript ? some resources    
[https://www.oreilly.com/ideas/what-are-good-resources-for-learning-about-javascript](https://www.oreilly.com/ideas/what-are-good-resources-for-learning-about-javascript) *(moved)* · [archive](https://web.archive.org/web/20180329113100/https://www.oreilly.com/ideas/what-are-good-resources-for-learning-about-javascript)

