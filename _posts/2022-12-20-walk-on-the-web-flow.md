---
layout: post
title: "Walk on the web flow 20221220"
date: 2022-12-20 
tags : Jit Aot Shell Api Logging Memory Heap Functionnal Paradigm Copilot Lawsuit Draw Architecture Spring Springboot Devops G1 Distributed Jailer Database Chatgpt Jol Layout Community Blog Jchampionconf Youtube Webflowwalk
---

## Architecture  

Types of distributed database and evolution with time (Distributed middleware + standalone database, Distributed storage, Native distributed architecture)    
* [https://oceanbase.medium.com/the-evolving-directions-of-distributed-database-technology-6def038742f1](https://oceanbase.medium.com/the-evolving-directions-of-distributed-database-technology-6def038742f1) · [archive](https://web.archive.org/web/20221129132141/https://oceanbase.medium.com/the-evolving-directions-of-distributed-database-technology-6def038742f1)    


## Dev   

JIT vs AOT in Java    
* [https://foojay.io/today/java-performance-ahead-of-time-versus-just-in-time/](https://foojay.io/today/java-performance-ahead-of-time-versus-just-in-time/) · [archive](https://web.archive.org/web/20221204150343/https://foojay.io/today/java-performance-ahead-of-time-versus-just-in-time/)   
* [https://docs.azul.com/prime/analyzing-tuning-warmup](https://docs.azul.com/prime/analyzing-tuning-warmup) · [archive](https://web.archive.org/web/20221007101353/https://docs.azul.com/prime/analyzing-tuning-warmup)    
* AOT exlained [https://www.slideshare.net/akihironishikawa/another-compilation-method-in-java-aot-ahead-of-time-compilation-82258865](https://www.slideshare.net/akihironishikawa/another-compilation-method-in-java-aot-ahead-of-time-compilation-82258865) · [archive](https://web.archive.org/web/20261209125252/https://www.slideshare.net/akihironishikawa/another-compilation-method-in-java-aot-ahead-of-time-compilation-82258865)  
* JIT vs AOT tradeOffs [https://www.infoq.com/presentations/jit-aot-tradeoffs/](https://www.infoq.com/presentations/jit-aot-tradeoffs/) · [archive](https://web.archive.org/web/20221201003229/https://www.infoq.com/presentations/jit-aot-tradeoffs/)        

An update on JVM logging   
* [https://inside.java/2022/11/07/sip071/](https://inside.java/2022/11/07/sip071/) · [archive](https://web.archive.org/web/20221128173920/https://inside.java/2022/11/07/sip071/)   

Ok, we know well Java Heap (Eden, Survivor, OldGen, ...) but beyond ?   
* [https://www.baeldung.com/java-memory-beyond-heap](https://www.baeldung.com/java-memory-beyond-heap) · [archive](https://web.archive.org/web/20221217070703/https://www.baeldung.com/java-memory-beyond-heap)    
* in a more visual way [https://foojay.io/today/demystifying-jvm-memory-management/](https://foojay.io/today/demystifying-jvm-memory-management/) · [archive](https://web.archive.org/web/20220928183617/https://foojay.io/today/demystifying-jvm-memory-management/)    
* humongous objects in Java and G1 regions impact [https://devblogs.microsoft.com/java/whats-the-deal-with-humongous-objects-in-java/](https://devblogs.microsoft.com/java/whats-the-deal-with-humongous-objects-in-java/) · [archive](https://web.archive.org/web/20221217045941/https://devblogs.microsoft.com/java/whats-the-deal-with-humongous-objects-in-java/)    

Functionnal paradigm : 
* Twitter thread "real benefits of Functional Programming" [https://twitter.com/jjenkov/status/1591379716736425985](https://twitter.com/jjenkov/status/1591379716736425985)      
* Zoom on paper [https://www.cs.kent.ac.uk/people/staff/dat/miranda/whyfp90.pdf](https://www.cs.kent.ac.uk/people/staff/dat/miranda/whyfp90.pdf) · [archive](https://web.archive.org/web/20221118191825/https://www.cs.kent.ac.uk/people/staff/dat/miranda/whyfp90.pdf)    
* Another one [https://www.cs.kent.ac.uk/people/staff/dat/miranda/wadler87.pdf](https://www.cs.kent.ac.uk/people/staff/dat/miranda/wadler87.pdf) · [archive](https://web.archive.org/web/20221024094158/https://www.cs.kent.ac.uk/people/staff/dat/miranda/wadler87.pdf)     
* Java status (in 2021) about FP paradigm [https://foojay.io/today/7-functional-programming-techniques-in-java-a-primer/](https://foojay.io/today/7-functional-programming-techniques-in-java-a-primer/) · [archive](https://web.archive.org/web/20221003202602/https://foojay.io/today/7-functional-programming-techniques-in-java-a-primer/)    

Spring 6 and SpringBoot 3 are ready    
* [https://vived.substack.com/p/the-new-age-for-spring-spring-framework](https://vived.substack.com/p/the-new-age-for-spring-spring-framework) *(moved)* · [archive](https://web.archive.org/web/20221208223138/https://vived.substack.com/p/the-new-age-for-spring-spring-framework)   
* [https://www.infoq.com/articles/josh-long-spring-6/](https://www.infoq.com/articles/josh-long-spring-6/) · [archive](https://web.archive.org/web/20221201195010/https://www.infoq.com/articles/josh-long-spring-6/)   

Real nice Youtube Tech chann about Java 
* [https://www.youtube.com/@JChampionsConf/streams](https://www.youtube.com/@JChampionsConf/streams) · [archive](https://web.archive.org/web/20221204064627/https://www.youtube.com/@JChampionsConf/streams)    

## Tool   

Nice tooling web page to understand shells   
* [https://explainshell.com/](https://explainshell.com/) · [archive](https://web.archive.org/web/20221219172928/https://explainshell.com/)    

Tool to help you learn Python, JavaScript, C, C++, and Java programming by visualizing code execution     
* [https://pythontutor.com/](https://pythontutor.com/) · [archive](https://web.archive.org/web/20221220173948/https://pythontutor.com/)    

Architecture drawing tool (by RedHat)    
* [https://www.redhat.com/architect/portfolio/tool/index.html](https://www.redhat.com/architect/portfolio/tool/index.html) · [archive](https://web.archive.org/web/20230410164931/https://www.redhat.com/architect/portfolio/tool/index.html)   

"Jailer is a tool for database subsetting, schema and data browsing"    
* [https://wisser.github.io/Jailer/](https://wisser.github.io/Jailer/) · [archive](https://web.archive.org/web/20221130190616/https://wisser.github.io/Jailer/)   

JOL Tool (Java Object Layout)     
* [https://github.com/openjdk/jol](https://github.com/openjdk/jol) · [archive](https://web.archive.org/web/20221207094859/https://github.com/openjdk/jol)    
* [https://www.baeldung.com/java-memory-layout](https://www.baeldung.com/java-memory-layout) · [archive](https://web.archive.org/web/20221006211435/https://www.baeldung.com/java-memory-layout)   
* [https://shipilev.net/jvm/objects-inside-out/](https://shipilev.net/jvm/objects-inside-out/) · [archive](https://web.archive.org/web/20210720185941/https://shipilev.net/jvm/objects-inside-out/)   

## Various

Public API catalog    
* [https://github.com/public-apis/public-apis](https://github.com/public-apis/public-apis) · [archive](https://web.archive.org/web/20221220160114/https://github.com/public-apis/public-apis)    

About usage of code on training IA, law suit with Github Copilot    
* [https://www.infoq.com/news/2022/11/lawsuit-github-copilot/](https://www.infoq.com/news/2022/11/lawsuit-github-copilot/) · [archive](https://web.archive.org/web/20221218004835/https://www.infoq.com/news/2022/11/lawsuit-github-copilot/)    

Devops for Java developers    
* [https://www.infoq.com/presentations/devops-java-devs/](https://www.infoq.com/presentations/devops-java-devs/) · [archive](https://web.archive.org/web/20221206172543/https://www.infoq.com/presentations/devops-java-devs/)    

Can't talk about it .... ChatGPT
* 10 things to do [https://twitter.com/volodarik/status/1600854935515844610](https://twitter.com/volodarik/status/1600854935515844610) · [archive](https://web.archive.org/web/20221212025643/https://twitter.com/volodarik/status/1600854935515844610)  
* Cloud computing explanation [http://highscalability.com/blog/2022/12/16/what-is-cloud-computing-according-to-chatgpt.html](http://highscalability.com/blog/2022/12/16/what-is-cloud-computing-according-to-chatgpt.html) *(moved)* · [archive](https://web.archive.org/web/20221220112821/http://highscalability.com/blog/2022/12/16/what-is-cloud-computing-according-to-chatgpt.html)      

Four models for developer community   
* [https://nordicapis.com/4-powerful-models-for-your-developer-champion-program/](https://nordicapis.com/4-powerful-models-for-your-developer-champion-program/) · [archive](https://web.archive.org/web/20221201054635/https://nordicapis.com/4-powerful-models-for-your-developer-champion-program/)   

Blogger (and famous one) reflexion    
* [https://www.hanselman.com/blog/i-got-tired](https://www.hanselman.com/blog/i-got-tired) · [archive](https://web.archive.org/web/20221219133755/https://www.hanselman.com/blog/i-got-tired)   
