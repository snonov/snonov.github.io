---
layout: post
title: "Walk on the web flow 20240219"
date: 2024-02-19
tags : Docker Spring Opendata Ocde Tracing Devsecops Kata Twitters Bluesky Discord Mastodon Threads Nostr Api Latency Tdd Design Donraab Noif Java Github Certification Systems Complex Web Bot Game Java22 Ai Plateform Gartner Trend Fosdem Jit Openrewrite Container Daggerio Sovereign Cloud Cd Forrester Cicd Documentation Gatsby Docusaurus Vale Multithreading Loom Virtualthread Atlantis Terraform Opentofu Aiforensics Media Juliaevans Linux Performance 1brc Cliffclick Kentbeck Ddd Guillaumelaforge Builder Functionnal Parser Javaparser Briangoetz Pattern Llm Size Stream Scholarpaper Debugging Alistaircockburn Hexagonal Springboot Roles Azure Mitchellhashimoto Ghostty Apache Pekko Actor Iac History Commit Openjdk Kevinbourrillion Guava Datamodel Javaclasses Javatypes Helm Webflowwalk
---

## Architecture  

Complex Adaptive Systems    
* [https://www.youtube.com/watch?v=l4-vpegxYPg](https://www.youtube.com/watch?v=l4-vpegxYPg) · [archive](https://web.archive.org/web/20231123102224/https://www.youtube.com/watch?v=l4-vpegxYPg)

Where the web is going    
* [https://www.youtube.com/watch?v=fIYYC_p_uU8](https://www.youtube.com/watch?v=fIYYC_p_uU8) · [archive](https://web.archive.org/web/20240131120944/https://www.youtube.com/watch?v=fIYYC_p_uU8) 

Java developers what lies ahead in the ai era (and plateform projection)     
* [https://medium.com/@emijiang6/java-developers-what-lies-ahead-in-the-ai-era-e36aa3c32b64](https://medium.com/@emijiang6/java-developers-what-lies-ahead-in-the-ai-era-e36aa3c32b64) · [archive](https://web.archive.org/web/20240121230347/https://medium.com/@emijiang6/java-developers-what-lies-ahead-in-the-ai-era-e36aa3c32b64)   

Tech trends (Gartner)    
* [https://www.beinformed.com/blog/gartners-top-10-tech-trends-2024-embracing-platform-engineering/](https://www.beinformed.com/blog/gartners-top-10-tech-trends-2024-embracing-platform-engineering/) *(moved)* · [archive](https://web.archive.org/web/20240101172154/https://www.beinformed.com/blog/gartners-top-10-tech-trends-2024-embracing-platform-engineering/)     

Keynote Kent Beck DDD europe 2023 (A Daily Practice of Empirical Software Design)     
* [https://www.youtube.com/watch?v=yBEcq23OgB4](https://www.youtube.com/watch?v=yBEcq23OgB4) · [archive](https://web.archive.org/web/20231231003804/https://www.youtube.com/watch?v=yBEcq23OgB4)

Brian Goetz, what is coming with pattern    
* [https://mail.openjdk.org/pipermail/amber-spec-experts/2024-January/003976.html](https://mail.openjdk.org/pipermail/amber-spec-experts/2024-January/003976.html) · [archive](https://web.archive.org/web/20240204020508/https://mail.openjdk.org/pipermail/amber-spec-experts/2024-January/003976.html)

Architecture hexagonale by Alistair Cockburn     
* [https://www.youtube.com/watch?v=Gsgisj1Ns40](https://www.youtube.com/watch?v=Gsgisj1Ns40) · [archive](https://web.archive.org/web/20261213084850/https://www.youtube.com/watch?v=Gsgisj1Ns40) 

History of IaC and generations      
* [https://www.endoflineblog.com/history-and-future-of-infrastructure-as-code](https://www.endoflineblog.com/history-and-future-of-infrastructure-as-code) · [archive](https://web.archive.org/web/20230928195255/https://www.endoflineblog.com/history-and-future-of-infrastructure-as-code)   
* [https://yehudacohen.substack.com/p/exploring-the-emerging-cloud-development](https://yehudacohen.substack.com/p/exploring-the-emerging-cloud-development) · [archive](https://web.archive.org/web/20230603054659/https://yehudacohen.substack.com/p/exploring-the-emerging-cloud-development)    

Kevin Bourrillion papers (ex team lead google guava)    
* Understanding classes and types in Java [https://docs.google.com/document/d/1G5dNQ0kQwA5zefGdP_nvFJByb63QNlz0XiSjltiJM84/preview?resourcekey=0-HXOJZriWDQ_lN0iqZR9nXQ#heading=h.h50plico4oi0](https://docs.google.com/document/d/1G5dNQ0kQwA5zefGdP_nvFJByb63QNlz0XiSjltiJM84/preview?resourcekey=0-HXOJZriWDQ_lN0iqZR9nXQ#heading=h.h50plico4oi0) · [archive](https://web.archive.org/web/20220124191541/https://docs.google.com/document/d/1G5dNQ0kQwA5zefGdP_nvFJByb63QNlz0XiSjltiJM84/preview?resourcekey=0-HXOJZriWDQ_lN0iqZR9nXQ#heading=h.h50plico4oi0)
* Data in Java programs a basic conceptual model [https://docs.google.com/document/d/1J-a_K87P-R3TscD4uW2Qsbt5BlBR_7uX_BekwJ5BLSE/preview](https://docs.google.com/document/d/1J-a_K87P-R3TscD4uW2Qsbt5BlBR_7uX_BekwJ5BLSE/preview) · [archive](https://web.archive.org/web/20211214135032/https://docs.google.com/document/d/1J-a_K87P-R3TscD4uW2Qsbt5BlBR_7uX_BekwJ5BLSE/preview)

## Dev   

Build docker image with Spring
* [https://www.geekyhacker.com/build-docker-images-in-spring-boot-3/](https://www.geekyhacker.com/build-docker-images-in-spring-boot-3/) · [archive](https://web.archive.org/web/20230618145556/https://www.geekyhacker.com/build-docker-images-in-spring-boot-3/)

Review distributed tracing 
* [https://medium.com/@vikas.taank_40391/a-quick-introduction-to-distributed-tracing-b0da0995e952](https://medium.com/@vikas.taank_40391/a-quick-introduction-to-distributed-tracing-b0da0995e952) · [archive](https://web.archive.org/web/20261213084824/https://medium.com/@vikas.taank_40391/a-quick-introduction-to-distributed-tracing-b0da0995e952)

On doing Katas   
* [https://blog.ploeh.dk/2020/01/13/on-doing-katas/](https://blog.ploeh.dk/2020/01/13/on-doing-katas/) · [archive](https://web.archive.org/web/20230928013800/https://blog.ploeh.dk/2020/01/13/on-doing-katas/)

What is API latency    
* [https://blog.postman.com/what-is-api-latency/](https://blog.postman.com/what-is-api-latency/) · [archive](https://web.archive.org/web/20240105101816/https://blog.postman.com/what-is-api-latency/)

About TDD and Design     
* [https://blog.thecodewhisperer.com/permalink/tdd-for-those-who-dont-know-how-to-design-software](https://blog.thecodewhisperer.com/permalink/tdd-for-those-who-dont-know-how-to-design-software) · [archive](https://web.archive.org/web/20240114200433/https://blog.thecodewhisperer.com/permalink/tdd-for-those-who-dont-know-how-to-design-software)   

Let me think ... What if java had no if ?   
* [https://donraab.medium.com/what-if-java-had-no-if-ea88d90b76c3](https://donraab.medium.com/what-if-java-had-no-if-ea88d90b76c3) · [archive](https://web.archive.org/web/20240416110850/https://donraab.medium.com/what-if-java-had-no-if-ea88d90b76c3)   

Bots rock/paper/scissors tournament    
* [https://github.com/royvanrijn/RPS](https://github.com/royvanrijn/RPS) · [archive](https://web.archive.org/web/20261213084918/https://github.com/royvanrijn/RPS)    

Java 22 preview :      
* [https://www.loicmathieu.fr/wordpress/informatique/java-22-quoi-de-neuf/](https://www.loicmathieu.fr/wordpress/informatique/java-22-quoi-de-neuf/) · [archive](https://web.archive.org/web/20240108115528/https://www.loicmathieu.fr/wordpress/informatique/java-22-quoi-de-neuf/)    

FOSDEM 2023 :    
* JIT as a service [https://archive.fosdem.org/2023/schedule/event/jit/](https://archive.fosdem.org/2023/schedule/event/jit/) · [archive](https://web.archive.org/web/20231211195202/https://archive.fosdem.org/2023/schedule/event/jit/)
* OpenRewrite migration [https://archive.fosdem.org/2023/schedule/event/migrations/](https://archive.fosdem.org/2023/schedule/event/migrations/) · [archive](https://web.archive.org/web/20231208183854/https://archive.fosdem.org/2023/schedule/event/migrations/)
* Container database [https://archive.fosdem.org/2023/schedule/event/container_database_containers/](https://archive.fosdem.org/2023/schedule/event/container_database_containers/) · [archive](https://web.archive.org/web/20231204171626/https://archive.fosdem.org/2023/schedule/event/container_database_containers/)
* Automate documentation [https://archive.fosdem.org/2023/schedule/event/how_to_automate_documentation_workflow_for_developers/](https://archive.fosdem.org/2023/schedule/event/how_to_automate_documentation_workflow_for_developers/) · [archive](https://web.archive.org/web/20231208162544/https://archive.fosdem.org/2023/schedule/event/how_to_automate_documentation_workflow_for_developers/)
* Dagger.io [https://archive.fosdem.org/2023/schedule/event/build_cicd_pipelines_as_code_run_them_anywhere/](https://archive.fosdem.org/2023/schedule/event/build_cicd_pipelines_as_code_run_them_anywhere/) · [archive](https://web.archive.org/web/20231206211321/https://archive.fosdem.org/2023/schedule/event/build_cicd_pipelines_as_code_run_them_anywhere/)
* Sovereign cloud room [https://archive.fosdem.org/2023/schedule/track/sovereign_cloud/](https://archive.fosdem.org/2023/schedule/track/sovereign_cloud/) · [archive](https://web.archive.org/web/20231002115110/https://archive.fosdem.org/2023/schedule/track/sovereign_cloud/)

Fosdem 2024 :    
* Openjdk, decade of updates [https://fosdem.org/2024/schedule/event/fosdem-2024-2427-a-decade-of-jdk-updates-in-openjdk/](https://fosdem.org/2024/schedule/event/fosdem-2024-2427-a-decade-of-jdk-updates-in-openjdk/) *(moved)* · [archive](https://web.archive.org/web/20240110141348/https://fosdem.org/2024/schedule/event/fosdem-2024-2427-a-decade-of-jdk-updates-in-openjdk/)
* State of openjdk [https://fosdem.org/2024/schedule/event/fosdem-2024-3254-the-state-of-openjdk/](https://fosdem.org/2024/schedule/event/fosdem-2024-3254-the-state-of-openjdk/) *(moved)* · [archive](https://web.archive.org/web/20240110141239/https://fosdem.org/2024/schedule/event/fosdem-2024-3254-the-state-of-openjdk/)   
* Virtual threads [https://fosdem.org/2024/schedule/event/fosdem-2024-3255-virtual-thread-s-next-steps/](https://fosdem.org/2024/schedule/event/fosdem-2024-3255-virtual-thread-s-next-steps/) *(moved)* · [archive](https://web.archive.org/web/20240228064239/https://fosdem.org/2024/schedule/event/fosdem-2024-3255-virtual-thread-s-next-steps/)
* Safepoints [https://fosdem.org/2024/schedule/event/fosdem-2024-1675-inner-workings-of-safepoints/](https://fosdem.org/2024/schedule/event/fosdem-2024-1675-inner-workings-of-safepoints/) *(moved)* · [archive](https://web.archive.org/web/20240304124423/https://fosdem.org/2024/schedule/event/fosdem-2024-1675-inner-workings-of-safepoints/)
* Safepoint slides [https://fosdem.org/2024/events/attachments/fosdem-2024-1675-inner-workings-of-safepoints/slides/22456/FOSDEM_inner_workings_of_safepoints_TYfntwg.pdf](https://fosdem.org/2024/events/attachments/fosdem-2024-1675-inner-workings-of-safepoints/slides/22456/FOSDEM_inner_workings_of_safepoints_TYfntwg.pdf) *(moved)* · [archive](https://web.archive.org/web/20240216092717/https://fosdem.org/2024/events/attachments/fosdem-2024-1675-inner-workings-of-safepoints/slides/22456/FOSDEM_inner_workings_of_safepoints_TYfntwg.pdf)

Java multithreading    
* [https://www.infoq.com/presentations/virtual-threads-lightweight-concurrency/](https://www.infoq.com/presentations/virtual-threads-lightweight-concurrency/) · [archive](https://web.archive.org/web/20240118031337/https://www.infoq.com/presentations/virtual-threads-lightweight-concurrency/)
* [https://graciano.dev/2024/01/12/weekend-reading-list-208/](https://graciano.dev/2024/01/12/weekend-reading-list-208/) · [archive](https://web.archive.org/web/20240119060028/https://graciano.dev/2024/01/12/weekend-reading-list-208/)
* [https://www.reddit.com/r/java/comments/193ffvz/project_loom_not_only_virtual_threads/](https://www.reddit.com/r/java/comments/193ffvz/project_loom_not_only_virtual_threads/) · [archive](https://web.archive.org/web/20241216184019/https://www.reddit.com/r/java/comments/193ffvz/project_loom_not_only_virtual_threads/)

Java beyond loom     
* [https://developers.redhat.com/articles/2023/10/03/beyond-loom-weaving-new-concurrency-patterns](https://developers.redhat.com/articles/2023/10/03/beyond-loom-weaving-new-concurrency-patterns) · [archive](https://web.archive.org/web/20240106233907/https://developers.redhat.com/articles/2023/10/03/beyond-loom-weaving-new-concurrency-patterns)

Linux perofrmance by Julia Evans    
* [https://jvns.ca/perf-zine.pdf](https://jvns.ca/perf-zine.pdf) · [archive](https://web.archive.org/web/20240128075950/https://jvns.ca/perf-zine.pdf)     

News from the one billion row challenge (Aka 1brc)     
* Cliff Click sur le 1BrC challenge [https://www.youtube.com/watch?v=NJNIbgV6j-Y](https://www.youtube.com/watch?v=NJNIbgV6j-Y) · [archive](https://web.archive.org/web/20240201002052/https://www.youtube.com/watch?v=NJNIbgV6j-Y)    
* Other languages results [https://hotforknowledge.com/2024/01/13/1brc-in-dotnet-among-fastest-on-linux-my-optimization-journey/#results-table](https://hotforknowledge.com/2024/01/13/1brc-in-dotnet-among-fastest-on-linux-my-optimization-journey/#results-table) · [archive](https://web.archive.org/web/20240129015037/https://hotforknowledge.com/2024/01/13/1brc-in-dotnet-among-fastest-on-linux-my-optimization-journey/#results-table)  
* Official results [https://www.morling.dev/blog/1brc-results-are-in/](https://www.morling.dev/blog/1brc-results-are-in/) · [archive](https://web.archive.org/web/20240213100648/https://www.morling.dev/blog/1brc-results-are-in/)    

Guillaume Laforge about Java builder functionnal approach
* [https://glaforge.dev/posts/2024/01/16/java-functional-builder-approach/](https://glaforge.dev/posts/2024/01/16/java-functional-builder-approach/) · [archive](https://web.archive.org/web/20240220232115/https://glaforge.dev/posts/2024/01/16/java-functional-builder-approach/)

Understanding Java Stream    
* [https://dzone.com/articles/understanding-lazy-evaluation-in-java-streams](https://dzone.com/articles/understanding-lazy-evaluation-in-java-streams) · [archive](https://web.archive.org/web/20240118195453/https://dzone.com/articles/understanding-lazy-evaluation-in-java-streams)

Debugging with the HotSpot Java virtual machine     
* [https://developers.redhat.com/articles/2023/09/29/how-we-solved-hotspot-performance-puzzle#problem_and_solution](https://developers.redhat.com/articles/2023/09/29/how-we-solved-hotspot-performance-puzzle#problem_and_solution) · [archive](https://web.archive.org/web/20240121164703/https://developers.redhat.com/articles/2023/09/29/how-we-solved-hotspot-performance-puzzle#problem_and_solution)  

From spring boot 2 to spring boot 3    
* [https://snicoll.be/presentations/2024/spring-meetup-paris/slides.pdf](https://snicoll.be/presentations/2024/spring-meetup-paris/slides.pdf) · [archive](https://web.archive.org/web/20261213085156/https://snicoll.be/presentations/2024/spring-meetup-paris/slides.pdf)

## Tool   

Devsecop tools    
* [https://blog.sonatype.com/devsecops-tools-a-beginners-guide](https://blog.sonatype.com/devsecops-tools-a-beginners-guide) *(moved)* · [archive](https://web.archive.org/web/20240211011345/https://blog.sonatype.com/devsecops-tools-a-beginners-guide)

CD foundation trainings   
* [https://cd.foundation/training/](https://cd.foundation/training/) · [archive](https://web.archive.org/web/20240107143948/https://cd.foundation/training/)   

Code and documentation tools    
* [https://www.gatsbyjs.com/docs/](https://www.gatsbyjs.com/docs/) · [archive](https://web.archive.org/web/20240213192855/https://www.gatsbyjs.com/docs/)
* [https://docusaurus.io/fr/](https://docusaurus.io/fr/) · [archive](https://web.archive.org/web/20240218015657/https://docusaurus.io/fr/)
* [https://vale.sh/docs/](https://vale.sh/docs/) *(moved)* · [archive](https://web.archive.org/web/20240209032948/https://vale.sh/docs/)

Terraform tool (PR automation)    
* [https://www.runatlantis.io/](https://www.runatlantis.io/) · [archive](https://web.archive.org/web/20240210183622/https://www.runatlantis.io/)
* [https://twitter.com/nmartignole/status/1745747021623861536](https://twitter.com/nmartignole/status/1745747021623861536)

OpenTofu GA    
* [https://opentofu.org/blog/opentofu-is-going-ga/](https://opentofu.org/blog/opentofu-is-going-ga/) · [archive](https://web.archive.org/web/20240216013721/https://opentofu.org/blog/opentofu-is-going-ga/)

Tool data media analysis    
* [https://medialab.sciencespo.fr/outils/](https://medialab.sciencespo.fr/outils/) · [archive](https://web.archive.org/web/20230927221507/https://medialab.sciencespo.fr/outils/)    

Tool, lib JavaParser    
* [https://javaparser.org/](https://javaparser.org/) · [archive](https://web.archive.org/web/20221102110027/https://javaparser.org/)
* [https://github.com/javaparser/javaparser](https://github.com/javaparser/javaparser) · [archive](https://web.archive.org/web/20240210232003/https://github.com/javaparser/javaparser)

AI tool on scholar paper    
* [https://scholarai.io](https://scholarai.io) · [archive](https://web.archive.org/web/20240215185830/https://scholarai.io)  

Tools in API landscape  
* [https://apilandscape.apiscene.io/](https://apilandscape.apiscene.io/) · [archive](https://web.archive.org/web/20231004002136/https://apilandscape.apiscene.io/)

Roles Matrix with their rights in Azure
* [https://www.azadvertizer.net/azrolesadvertizer_all.html](https://www.azadvertizer.net/azrolesadvertizer_all.html) · [archive](https://web.archive.org/web/20240120014938/https://www.azadvertizer.net/azrolesadvertizer_all.html)

Introduction Ghostty by Mitchell Hashimoto  
* [https://mitchellh.com/writing/ghostty-and-useful-zig-patterns](https://mitchellh.com/writing/ghostty-and-useful-zig-patterns) · [archive](https://web.archive.org/web/20240110001551/https://mitchellh.com/writing/ghostty-and-useful-zig-patterns)

Apache Pekko (fork after Actor BSL license adoption of Akka)   
* [https://www.infoq.com/news/2024/02/apache-pekko-actor](https://www.infoq.com/news/2024/02/apache-pekko-actor) · [archive](https://web.archive.org/web/20240217101912/https://www.infoq.com/news/2024/02/apache-pekko-actor)

Tool Helm Java     
* [https://github.com/manusa/helm-java](https://github.com/manusa/helm-java) · [archive](https://web.archive.org/web/20251115113307/https://github.com/manusa/helm-java)
* [https://blog.marcnuri.com/ahoy-helm-java](https://blog.marcnuri.com/ahoy-helm-java) · [archive](https://web.archive.org/web/20240228144759/https://blog.marcnuri.com/ahoy-helm-java)

## Various

Open Data countries ranking    
* [https://www.data.gouv.fr/fr/posts/la-france-classee-1e-europeenne-et-2e-mondiale-en-matiere-dopen-data/](https://www.data.gouv.fr/fr/posts/la-france-classee-1e-europeenne-et-2e-mondiale-en-matiere-dopen-data/) *(moved)* · [archive](https://web.archive.org/web/20240125184515/https://www.data.gouv.fr/fr/posts/la-france-classee-1e-europeenne-et-2e-mondiale-en-matiere-dopen-data/)
* OCDE report : [https://www.oecd-ilibrary.org/governance/2023-oecd-open-useful-and-re-usable-data-ourdata-index_a37f51c3-en](https://www.oecd-ilibrary.org/governance/2023-oecd-open-useful-and-re-usable-data-ourdata-index_a37f51c3-en) · [archive](https://web.archive.org/web/20240126024651/https://www.oecd-ilibrary.org/governance/2023-oecd-open-useful-and-re-usable-data-ourdata-index_a37f51c3-en)
* Open Data Maturity 2023 REport [https://data.europa.eu/sites/default/files/odm2023_report.pdf](https://data.europa.eu/sites/default/files/odm2023_report.pdf) · [archive](https://web.archive.org/web/20240105010557/https://data.europa.eu/sites/default/files/odm2023_report.pdf)

Twitters killer    
* [https://www.technologyreview.com/2024/01/08/1085109/decentralized-social-media-elon-musk-twitter-bluesky-mastodon-discord-breakthrough-technologies/](https://www.technologyreview.com/2024/01/08/1085109/decentralized-social-media-elon-musk-twitter-bluesky-mastodon-discord-breakthrough-technologies/) · [archive](https://web.archive.org/web/20240206143642/https://www.technologyreview.com/2024/01/08/1085109/decentralized-social-media-elon-musk-twitter-bluesky-mastodon-discord-breakthrough-technologies/)

Github certification    
* [https://github.blog/2024-01-08-github-certifications-are-generally-available/](https://github.blog/2024-01-08-github-certifications-are-generally-available/) *(moved)* · [archive](https://web.archive.org/web/20240218165809/https://github.blog/2024-01-08-github-certifications-are-generally-available/)    
* [https://resources.github.com/learn/certifications/](https://resources.github.com/learn/certifications/) *(moved)* · [archive](https://web.archive.org/web/20240209063205/https://resources.github.com/learn/certifications/)    

CICD Forrester analysis 2023
* [https://reprints2.forrester.com/#/assets/2/1392/RES178494/report](https://reprints2.forrester.com/#/assets/2/1392/RES178494/report) · [archive](https://web.archive.org/web/20240219203051/https://reprints2.forrester.com/#/assets/2/1392/RES178494/report)   

AI Forensics     
* [https://aiforensics.org/about](https://aiforensics.org/about) · [archive](https://web.archive.org/web/20231215164131/https://aiforensics.org/about)  

Constraint driven innovation   
* [https://mvdirona.com/jrh/talksandpapers/JamesHamiltonCIDR2024.pdf](https://mvdirona.com/jrh/talksandpapers/JamesHamiltonCIDR2024.pdf) · [archive](https://web.archive.org/web/20240121084039/https://mvdirona.com/jrh/talksandpapers/JamesHamiltonCIDR2024.pdf)    

LLM size in real world     
* [https://medium.com/@georgeanil/visualizing-size-of-large-language-models-ec576caa5557](https://medium.com/@georgeanil/visualizing-size-of-large-language-models-ec576caa5557) · [archive](https://web.archive.org/web/20240130015326/https://medium.com/@georgeanil/visualizing-size-of-large-language-models-ec576caa5557)

Power of conventional commit  
* [https://julien.ponge.org/blog/the-power-of-conventional-commits/](https://julien.ponge.org/blog/the-power-of-conventional-commits/) · [archive](https://web.archive.org/web/20240210163848/https://julien.ponge.org/blog/the-power-of-conventional-commits/)
