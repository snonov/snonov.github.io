---
layout: post
title: "Walk on the web flow 20241008"
date: 2024-10-08
tags : Jvm Gc Zgc Dolma Dataset Llm Gpt3 Cost N8n Ai Automation Deployment Sdkman Distribution Silverbullet Log Stacktrace Filter Molmo Contamination Tracing Energy Paradox Kata Api Jdk Library Releasetrain Amber Java Martinfowler Refactoring Book Reading Students Codereadingclub Data Rag Langchain4j Functional Modeling Open Custom Llama Llama32 Ddia Dataintensive Devoxx Maven4 Tabby Djl Podman Jextract Jbang Java10 Java18 Javaflame Challenge Streamgathers Jep485 Collections Git Bisect Script Aiassistant Cassandra Columnfamily Hbase Buildpack Container Webflowwalk
---

## Architecture  

Deep-dive of ZGC's Architecture       
	• [https://dev.java/learn/jvm/tool/garbage-collection/zgc-deepdive/](https://dev.java/learn/jvm/tool/garbage-collection/zgc-deepdive/) · [archive](https://web.archive.org/web/20240521032608/https://dev.java/learn/jvm/tool/garbage-collection/zgc-deepdive/)     

Llm deployment       
	• [https://www.infoq.com/articles/navigating-llm-deployment/](https://www.infoq.com/articles/navigating-llm-deployment/) · [archive](https://web.archive.org/web/20240926142844/https://www.infoq.com/articles/navigating-llm-deployment/)      

No silver bullet source    
	• [https://www.cs.unc.edu/techreports/86-020.pdf](https://www.cs.unc.edu/techreports/86-020.pdf) · [archive](https://web.archive.org/web/20240929173555/https://www.cs.unc.edu/techreports/86-020.pdf)      

How llm api works     
	• [https://til.simonwillison.net/llms/streaming-llm-apis](https://til.simonwillison.net/llms/streaming-llm-apis) · [archive](https://web.archive.org/web/20241005003336/https://til.simonwillison.net/llms/streaming-llm-apis)      

Tip and tail model of Java library development (deliver train compliance)         
	• [https://mail.openjdk.org/pipermail/jdk-dev/2024-October/009433.html](https://mail.openjdk.org/pipermail/jdk-dev/2024-October/009433.html) · [archive](https://web.archive.org/web/20241006195719/https://mail.openjdk.org/pipermail/jdk-dev/2024-October/009433.html)         
	• [https://openjdk.org/jeps/14](https://openjdk.org/jeps/14) · [archive](https://web.archive.org/web/20241008035147/https://openjdk.org/jeps/14)       
	• [https://www.youtube.com/watch?v=NV4v7KXKQ-c](https://www.youtube.com/watch?v=NV4v7KXKQ-c) · [archive](https://web.archive.org/web/20241006105944/https://www.youtube.com/watch?v=NV4v7KXKQ-c)        

Amber (java jdk) overview        
	• [https://www.selikoff.net/2024/10/03/2024-dev2next-project-amber/](https://www.selikoff.net/2024/10/03/2024-dev2next-project-amber/) · [archive](https://web.archive.org/web/20241003234337/https://www.selikoff.net/2024/10/03/2024-dev2next-project-amber/)      

Martin Fowler about Refactoring book          
	• [https://www.youtube.com/watch?v=CjCJ76oZXTE](https://www.youtube.com/watch?v=CjCJ76oZXTE) · [archive](https://web.archive.org/web/20241003153810/https://www.youtube.com/watch?v=CjCJ76oZXTE)            

DDIA Design Data Intensive applicaiton     
	• [https://muratbuffalo.blogspot.com/2024/10/ddia-chp-7-transactions-part-1.html](https://muratbuffalo.blogspot.com/2024/10/ddia-chp-7-transactions-part-1.html) · [archive](https://web.archive.org/web/20241103064113/https://muratbuffalo.blogspot.com/2024/10/ddia-chp-7-transactions-part-1.html)      

Ai integration for Java        
	• [https://www.infoq.com/presentations/ai-java-integrate](https://www.infoq.com/presentations/ai-java-integrate) · [archive](https://web.archive.org/web/20241009111836/https://www.infoq.com/presentations/ai-java-integrate)      

Note on Cassandra and Hbase (not same Column family store)     
	• [https://medium.com/@saeed.vayghani/a-note-on-apache-cassandra-and-hbase-e39ebfc88ec6](https://medium.com/@saeed.vayghani/a-note-on-apache-cassandra-and-hbase-e39ebfc88ec6) · [archive](https://web.archive.org/web/20251102214834/https://medium.com/@saeed.vayghani/a-note-on-apache-cassandra-and-hbase-e39ebfc88ec6)      

## Dev   

Java Sream Gathers (JEP 485)      
	• [https://horstmann.com/unblog/2024-10-01/index.html](https://horstmann.com/unblog/2024-10-01/index.html) · [archive](https://web.archive.org/web/20241008183857/https://horstmann.com/unblog/2024-10-01/index.html)       

Futur Collections     
	• [https://inside.java/2024/10/08/future-collections/](https://inside.java/2024/10/08/future-collections/) · [archive](https://web.archive.org/web/20241107073552/https://inside.java/2024/10/08/future-collections/)      

JLDD challenge (split letters ibn a String into lists)        
	• [https://donraab.medium.com/jldd-challenge-arrives-in-the-den-7221653c7f31](https://donraab.medium.com/jldd-challenge-arrives-in-the-den-7221653c7f31) · [archive](https://web.archive.org/web/20241008204855/https://donraab.medium.com/jldd-challenge-arrives-in-the-den-7221653c7f31)      

Filtering java stack trace logs       
	• [https://nurkiewicz.com/2012/03/filtering-irrelevant-stack-trace-lines.html](https://nurkiewicz.com/2012/03/filtering-irrelevant-stack-trace-lines.html) · [archive](https://web.archive.org/web/20220629095234/https://nurkiewicz.com/2012/03/filtering-irrelevant-stack-trace-lines.html)      

Some kata to practise          
	• [https://github.com/orgs/codeworks-jvm/repositories?q=kata](https://github.com/orgs/codeworks-jvm/repositories?q=kata) · [archive](https://web.archive.org/web/20261213100855/https://github.com/orgs/codeworks-jvm/repositories?q=kata)       


Code reading club           
	• [https://www.selikoff.net/2024/10/03/2024-dev2next-reading-code/](https://www.selikoff.net/2024/10/03/2024-dev2next-reading-code/) · [archive](https://web.archive.org/web/20241004013526/https://www.selikoff.net/2024/10/03/2024-dev2next-reading-code/)      
	• [https://maritvandijk.com/code-reading-club/](https://maritvandijk.com/code-reading-club/) · [archive](https://web.archive.org/web/20240719120001/https://maritvandijk.com/code-reading-club/)        
	• [https://github.com/CodeReadingClubs/Resources/tree/trunk/StarterKit](https://github.com/CodeReadingClubs/Resources/tree/trunk/StarterKit) · [archive](https://web.archive.org/web/20230120081337/https://github.com/CodeReadingClubs/Resources/tree/trunk/StarterKit)      

RAG in Java (Langchain4j)       
	• [https://www.youtube.com/watch?v=0yJV7iW1hFk](https://www.youtube.com/watch?v=0yJV7iW1hFk) · [archive](https://web.archive.org/web/20241007044500/https://www.youtube.com/watch?v=0yJV7iW1hFk)      

How functional programming help for web applications        
	• [https://www.infoq.com/articles/functional-programming-web-app](https://www.infoq.com/articles/functional-programming-web-app) · [archive](https://web.archive.org/web/20241007094220/https://www.infoq.com/articles/functional-programming-web-app)      


Modling impact of LLM on developer experience     
	• [https://lethain.com/dx-llm-model/](https://lethain.com/dx-llm-model/) · [archive](https://web.archive.org/web/20241008145222/https://lethain.com/dx-llm-model/)      

Devoxx conference     
	• Maven 4 [https://www.youtube.com/watch?v=P1nDlF2vg1I](https://www.youtube.com/watch?v=P1nDlF2vg1I) · [archive](https://web.archive.org/web/20241031215827/https://www.youtube.com/watch?v=P1nDlF2vg1I)    
	• Naive to advance RAG [https://www.youtube.com/watch?v=RN7thifOmkI](https://www.youtube.com/watch?v=RN7thifOmkI) · [archive](https://web.archive.org/web/20241207105309/https://www.youtube.com/watch?v=RN7thifOmkI)      
	• Tabby for free copilot [https://www.youtube.com/watch?v=GFrkmFLU4LI](https://www.youtube.com/watch?v=GFrkmFLU4LI) · [archive](https://web.archive.org/web/20241008205956/https://www.youtube.com/watch?v=GFrkmFLU4LI)     
	• Cloud native Java Ai (DJL and Langchain4j) [https://www.youtube.com/watch?v=KIQFjX25X-U](https://www.youtube.com/watch?v=KIQFjX25X-U) · [archive](https://web.archive.org/web/20251025195453/https://www.youtube.com/watch?v=KIQFjX25X-U)    
	• Podman and Ai application with local llm [https://www.youtube.com/watch?v=KhZeXMMN1iI](https://www.youtube.com/watch?v=KhZeXMMN1iI) · [archive](https://web.archive.org/web/20261213101010/https://www.youtube.com/watch?v=KhZeXMMN1iI)    
	• Jextract [https://www.youtube.com/watch?v=SABrC1MbpZw](https://www.youtube.com/watch?v=SABrC1MbpZw) · [archive](https://web.archive.org/web/20241008155224/https://www.youtube.com/watch?v=SABrC1MbpZw)     
	• Digma [https://www.youtube.com/watch?v=aV4GfOuwryc](https://www.youtube.com/watch?v=aV4GfOuwryc) · [archive](https://web.archive.org/web/20241008213048/https://www.youtube.com/watch?v=aV4GfOuwryc)     
	• Jbang [https://www.youtube.com/watch?v=cpKwBbz1sf0](https://www.youtube.com/watch?v=cpKwBbz1sf0) · [archive](https://web.archive.org/web/20241218215457/https://www.youtube.com/watch?v=cpKwBbz1sf0)     
	• Java migration from 10 to 18 [https://www.youtube.com/watch?v=pT2dWsodUpQ](https://www.youtube.com/watch?v=pT2dWsodUpQ) · [archive](https://web.archive.org/web/20241206212124/https://www.youtube.com/watch?v=pT2dWsodUpQ)    
	• Java Flame [https://www.youtube.com/watch?v=zT6rBZhV2mo](https://www.youtube.com/watch?v=zT6rBZhV2mo) · [archive](https://web.archive.org/web/20261213101055/https://www.youtube.com/watch?v=zT6rBZhV2mo)     
	
	

## Tool   

Containerize Java applications with buildpacks     
	• [https://foojay.io/today/easily-containerize-java-applications-with-cloud-native-buildpacks/](https://foojay.io/today/easily-containerize-java-applications-with-cloud-native-buildpacks/) · [archive](https://web.archive.org/web/20241105125602/https://foojay.io/today/easily-containerize-java-applications-with-cloud-native-buildpacks/)      

Training llm dataset (Dolma)       
	• [https://arxiv.org/pdf/2402.00159](https://arxiv.org/pdf/2402.00159) · [archive](https://web.archive.org/web/20240503181659/https://arxiv.org/pdf/2402.00159)       


N8n automation ai tool      
	• [https://github.com/n8n-io/n8n](https://github.com/n8n-io/n8n) · [archive](https://web.archive.org/web/20241007103218/https://github.com/n8n-io/n8n)        
	• [https://n8n.io/](https://n8n.io/) · [archive](https://web.archive.org/web/20241008231405/https://n8n.io/)       

Sdkman ui     
	• [https://github.com/jagodevreede/sdkman-ui](https://github.com/jagodevreede/sdkman-ui) · [archive](https://web.archive.org/web/20240813223021/https://github.com/jagodevreede/sdkman-ui)      

Some Git material       
	• Git 2.47 news [https://github.blog/open-source/git/highlights-from-git-2-47/](https://github.blog/open-source/git/highlights-from-git-2-47/) *(moved)* · [archive](https://web.archive.org/web/20241008122253/https://github.blog/open-source/git/highlights-from-git-2-47/)        
	• Power of Git Bisect [https://foojay.io/today/unleashing-the-power-of-git-bisect/](https://foojay.io/today/unleashing-the-power-of-git-bisect/) · [archive](https://web.archive.org/web/20241008084106/https://foojay.io/today/unleashing-the-power-of-git-bisect/)         

## Ai and Llm

Using Ai assistant to script tools       
	• [https://www.docker.com/blog/using-an-ai-assistant-to-script-tools/](https://www.docker.com/blog/using-an-ai-assistant-to-script-tools/) · [archive](https://web.archive.org/web/20241008090954/https://www.docker.com/blog/using-an-ai-assistant-to-script-tools/)       

Llama 3.2 with open customizable models        
	• [https://www.infoq.com/news/2024/10/llama-3-2-multimodal](https://www.infoq.com/news/2024/10/llama-3-2-multimodal) · [archive](https://web.archive.org/web/20241008204824/https://www.infoq.com/news/2024/10/llama-3-2-multimodal)       

## Various

Some GPT3 key figures       
	• [https://lambdalabs.com/blog/demystifying-gpt-3](https://lambdalabs.com/blog/demystifying-gpt-3) *(moved)* · [archive](https://web.archive.org/web/20241008072753/https://lambdalabs.com/blog/demystifying-gpt-3)      

Tracing data contamination in models      
	• [https://arxiv.org/html/2308.08493v3](https://arxiv.org/html/2308.08493v3) · [archive](https://web.archive.org/web/20240414094339/https://arxiv.org/html/2308.08493v3)       

Molmo model        
	• [https://molmo.allenai.org/paper.pdf](https://molmo.allenai.org/paper.pdf) *(moved)* · [archive](https://web.archive.org/web/20241007024827/https://molmo.allenai.org/paper.pdf)      

Efficient paradox and energy consumption       
	• [https://hollycummins.com/efficiency-goto/](https://hollycummins.com/efficiency-goto/) · [archive](https://web.archive.org/web/20240615130030/https://hollycummins.com/efficiency-goto/)       

About reading difficulties    
	• [https://www.theatlantic.com/magazine/archive/2024/11/the-elite-college-students-who-cant-read-books/679945/](https://www.theatlantic.com/magazine/archive/2024/11/the-elite-college-students-who-cant-read-books/679945/) · [archive](https://web.archive.org/web/20241008210520/https://www.theatlantic.com/magazine/archive/2024/11/the-elite-college-students-who-cant-read-books/679945/)          

LLM and data generation             
	• [https://www.programmablemutter.com/p/after-software-eats-the-world-what](https://www.programmablemutter.com/p/after-software-eats-the-world-what) · [archive](https://web.archive.org/web/20241006165146/https://www.programmablemutter.com/p/after-software-eats-the-world-what)      
