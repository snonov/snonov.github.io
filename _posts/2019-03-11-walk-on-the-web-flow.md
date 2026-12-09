---
layout: post
title: "Walk on the web flow 20190311"
date: 2019-03-11
tags : Jvm Electron Http3 Spdy Quic Npm Rust Webscraping Memory Heap Profiling Netflix Python Calm Distributed Crdt Mint Elixir Spring Quarkus Kubernetes Migz Linkedin Governance Webflowwalk
---

## Architecture   

HTTP3   
* [https://www.jesuisundev.com/comprendre-http3-en-5-minutes/](https://www.jesuisundev.com/comprendre-http3-en-5-minutes/) · [archive](https://web.archive.org/web/20190311125454/https://www.jesuisundev.com/comprendre-http3-en-5-minutes/)   
* QUIC [https://www.chromium.org/quic](https://www.chromium.org/quic) · [archive](https://web.archive.org/web/20190311222031/https://www.chromium.org/quic) and [https://www.potaroo.net/ispcol/2019-03/quic.html](https://www.potaroo.net/ispcol/2019-03/quic.html) *(moved)* · [archive](https://web.archive.org/web/20190304093121/https://www.potaroo.net/ispcol/2019-03/quic.html)   
* SPDY [https://dev.chromium.org/spdy/spdy-whitepaper](https://dev.chromium.org/spdy/spdy-whitepaper) *(moved)* · [archive](https://web.archive.org/web/20190310024206/https://dev.chromium.org/spdy/spdy-whitepaper)   
* HTTP2 et SPDY [https://micropyramid.com/blog/http2-spdy-protocol-make-http-faster-and-safer/](https://micropyramid.com/blog/http2-spdy-protocol-make-http-faster-and-safer/) · [archive](https://web.archive.org/web/20161019045715/https://micropyramid.com/blog/http2-spdy-protocol-make-http-faster-and-safer/)   

NPM adopt RUST   
* [https://www.infoq.com/news/2019/03/rust-npm-performance](https://www.infoq.com/news/2019/03/rust-npm-performance) · [archive](https://web.archive.org/web/20190401000124/https://www.infoq.com/news/2019/03/rust-npm-performance)   

Netflix, python : mathematical engineering platform   
* [https://medium.com/netflix-techblog/design-principles-for-mathematical-engineering-in-experimentation-platform-15b3ea143b1f](https://medium.com/netflix-techblog/design-principles-for-mathematical-engineering-in-experimentation-platform-15b3ea143b1f) · [archive](https://web.archive.org/web/20190311152819/https://medium.com/netflix-techblog/design-principles-for-mathematical-engineering-in-experimentation-platform-15b3ea143b1f)

CALM (Consistency as Logical Monotonicity)   
* [https://blog.acolyer.org/2019/03/06/keeping-calm-when-distributed-consistency-is-easy/](https://blog.acolyer.org/2019/03/06/keeping-calm-when-distributed-consistency-is-easy/) · [archive](https://web.archive.org/web/20190307012454/https://blog.acolyer.org/2019/03/06/keeping-calm-when-distributed-consistency-is-easy/)

## Dev    

Profiling sampling bias   
* [http://blog.ragozin.info/2019/03/lies-darn-lies-and-sampling-bias.html](http://blog.ragozin.info/2019/03/lies-darn-lies-and-sampling-bias.html) · [archive](https://web.archive.org/web/20190311152652/http://blog.ragozin.info/2019/03/lies-darn-lies-and-sampling-bias.html)

JVM memory footprint   
* [https://spring.io/blog/2019/03/11/memory-footprint-of-the-jvm](https://spring.io/blog/2019/03/11/memory-footprint-of-the-jvm) · [archive](https://web.archive.org/web/20190311161611/https://spring.io/blog/2019/03/11/memory-footprint-of-the-jvm)

solution to distributed consensus   
* [https://blog.acolyer.org/2019/03/08/a-generalised-solution-to-distributed-consensus/](https://blog.acolyer.org/2019/03/08/a-generalised-solution-to-distributed-consensus/) · [archive](https://web.archive.org/web/20190311144209/https://blog.acolyer.org/2019/03/08/a-generalised-solution-to-distributed-consensus/)

Spring, Springboot and java developers   
* [https://spring.io/blog/2019/03/07/has-there-ever-been-a-better-time-to-become-a-java-developer](https://spring.io/blog/2019/03/07/has-there-ever-been-a-better-time-to-become-a-java-developer) · [archive](https://web.archive.org/web/20190330053126/https://spring.io/blog/2019/03/07/has-there-ever-been-a-better-time-to-become-a-java-developer)

## Tool   

Webscraping with Electron   
* [https://fr.jeffprod.com/blog/2019/web-scraping-avec-electron/](https://fr.jeffprod.com/blog/2019/web-scraping-avec-electron/) · [archive](https://web.archive.org/web/20190330043435/https://fr.jeffprod.com/blog/2019/web-scraping-avec-electron/)
* Electron homepage [https://electronjs.org/](https://electronjs.org/) · [archive](https://web.archive.org/web/20190311012759/https://electronjs.org/)

HTrace simple Swiss Army knife for http/https troubleshooting and profiling   
* [https://github.com/trimstray/htrace.sh](https://github.com/trimstray/htrace.sh) · [archive](https://web.archive.org/web/20190311073654/https://github.com/trimstray/htrace.sh)

Mint, a new http client for Elixir    
* [https://elixir-lang.org/blog/2019/02/25/mint-a-new-http-library-for-elixir/](https://elixir-lang.org/blog/2019/02/25/mint-a-new-http-library-for-elixir/) · [archive](https://web.archive.org/web/20190226045132/https://elixir-lang.org/blog/2019/02/25/mint-a-new-http-library-for-elixir/)

New UI for Spring Initializr    
* [https://spring.io/blog/2019/03/05/spring-initializr-new-ui](https://spring.io/blog/2019/03/05/spring-initializr-new-ui) · [archive](https://web.archive.org/web/20190330122515/https://spring.io/blog/2019/03/05/spring-initializr-new-ui)
* Initializr Home repository [https://github.com/spring-io/initializr](https://github.com/spring-io/initializr) · [archive](https://web.archive.org/web/20180611012634/https://github.com/spring-io/initializr)

Quarkus, A Kubernetes Native Java stack tailored for GraalVM & OpenJDK HotSpot, crafted from the best of breed Java libraries and standards      
* [https://quarkus.io/](https://quarkus.io/) · [archive](https://web.archive.org/web/20190309094015/https://quarkus.io/)

MiGz from LinkedIn   
* [https://engineering.linkedin.com/blog/2019/02/migz-for-compression-and-decompression](https://engineering.linkedin.com/blog/2019/02/migz-for-compression-and-decompression) *(moved)* · [archive](https://web.archive.org/web/20190221141626/https://engineering.linkedin.com/blog/2019/02/migz-for-compression-and-decompression)
* MiGz Home [https://github.com/linkedin/migz](https://github.com/linkedin/migz) · [archive](https://web.archive.org/web/20201224135919/https://github.com/linkedin/migz)

## Various   

Data governance    
* [https://orientdb.com/why-todays-data-governance-requires-a-nosql-database/](https://orientdb.com/why-todays-data-governance-requires-a-nosql-database/) *(moved)* · [archive](https://web.archive.org/web/20190720220011/https://orientdb.com/why-todays-data-governance-requires-a-nosql-database/)

