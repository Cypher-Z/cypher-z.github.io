---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

{% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "https://cdn.jsdelivr.net/gh/" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json" %}

<span class='anchor' id='about-me'></span>

# 🧑‍💻 About Me

I am an Research Assistant Professor of [Institute for Network Sciences and Cyberspace](https://www.insc.tsinghua.edu.cn), Tsinghua University. My research focuses on enhancing the security of critical network infrastructures. I am broadly interested in network security, cellular system security, and data-driven approaches to security. My recent work investigates security vulnerabilities in 4G/5G cellular networks and the Public Key Infrastructure (PKI). Prior to my current position, I was a postdoctoral fellow at Tsinghua University from 2022 to 2024, co-advised by Professor [Haixin Duan](https://netsec.ccert.edu.cn/people/duanhx/). I received my Doctoral degree in Computer Science and Technology at Tsinghua in 2022, and my Bachelor degree in Fundamental Science of Mathematics and Physics at Tsinghua in 2017.

📣 <span style="color:red;"> Hiring: Our group is continuously looking for highly motivated PhD/Master/undergraduate students and research interns, please free to reach out via email (zhangyiming@tsinghua.edu.cn).</span>

I also welcome academic collaborations in any form—please don’t hesitate to get in touch.


# 🔥 News
- *2026.02*: Won the NDSS 2026 Distinguished Paper Award.
- *2025.12*: One paper accpeted by USENIX Security 2026.
- *2025.12*: Two papers accpeted by NDSS 2026.
- *2025.08*: One paper accpeted by ACM IMC 2025.
- *2025.07*: I will serve as a TPC member of ACM IMC 2026.
- *2025.05*: Two papers accpeted by ACM IMC 2025.
- *2025.02*: Joined the Institute for Network Sciences and Cyberspace at Tsinghua as a faculty.

# 📝 Publications 

(*: Equal Contribution; #: Corresponding Author)

## 2027
- [Looping the Core: Exploiting GTP-U Forwarding Semantics in Cellular Networks].Yaru Yang, **Yiming Zhang**, Tao Wan, Bo Zhou, Haixin Duan, Liqian Hao, Xiaofeng Zheng, Guixin Pan. **NDSS 2027** (CCF-A, Big4).
- [Standards-to-Surface: A Comprehensive Evaluation of Windows Code-Signing (Non)Compliance]. Hanqing Zhao, **Yiming Zhang**, Lingyun Ying, Zi-Quan You, Baojun Liu, Haixin Duan, Shuhao Zhang, Huquan Jin. **NDSS 2027** (CCF-A, Big4).

## 2026
- [One Click to Leak: Characterizing the Real-World Usage and Threat Impact of MNO-based Single Sign-On Websites]. Jiasheng Huang, Mingxuan Liu, Pei Chen, Baojun Liu, **Yiming Zhang**, Geng Hong, Zhenrui Zhang, Hai Yang, Haixin Duan, Hui Jiang. **CCS 2026** (CCF-A, Big4).
- [Unintended Revelations and Risks: Understanding Cellular DNS Leakage on the Public Internet]. **Yiming Zhang**, Hang Zhou, Tao Wan, Haixin Duan, Liqian Hao, Baojun Liu, Chaoyi Lu, Jingying Zhou. **ACM IMC 2026** (CCF-B).
- [H3Act: Automated Measuring Semantic Conversion Anomalies of HTTP/3-to-HTTP/1.1 Translation in CDNs]. Qihang Peng, Siyuan Tian, Yongxin Qiu, Jinyang Huang, Yaru Yang, Xiang Li, Jia Zhang, **Yiming Zhang**, Haixin Duan, Yunsenxiao Lin, Shugen Chen, Liqun Yang. **USENIX Security 2026** (CCF-A, Big4).
- [Cracks in the Walled Garden: Dissecting the Gray-Market of Unauthorized iOS App Distribution via Ad Hoc Sideloading](files/usenix26-ios.pdf) Yijing Liu, **Yiming Zhang**, Baojun Liu, Haixin Duan. **USENIX Security 2026** (CCF-A, Big4).
- [Understanding the Status and Strategies of the Code Signing Abuse Ecosystem](files/ndss26-codesign.pdf). Hanqing Zhao, **Yiming Zhang#**, Lingyun Ying#, Mingming Zhang, Baojun Liu,Haixin Duan, Zi-Quan You, Shuhao Zhang. **NDSS 2026** (CCF-A, Big4).
- [Small Cell, Big Risk: A Security Assessment of 4G LTE Femtocells in the Wild](files/ndss26-femtocell.pdf). Yaru Yang, **Yiming Zhang#**, Tao Wan, Haixin Duan#, Deliang Chang, Yishen Li, Shujun Tang. **NDSS 2026 (Distinguished Paper Award)** (CCF-A, Big4).

## 2025
- [Analyzing Compliance and Complications of Integrating  Internationalized X.509 Certificates](files/imc25-unicert.pdf). Mingming Zhang, Jinfeng Guo, **Yiming Zhang#**, Shenglin Zhang#, Baojun Liu, Hanqing Zhao, Xiang Li, Haixin Duan. **ACM IMC 2025** (CCF-B)
- [Chaos in the Chain: Evaluate Deployment and Construction Compliance of Web PKI Certificate Chain](files/imc25-chain.pdf). Jia Yao, **Yiming Zhang#**, Baojun Liu#, Zhan Liu, Mingming Zhang, Haixin Duan, **ACM IMC 2025** (CCF-B).
- [Dive into the cloud: Unveiling the (Ab)usage of Serverless Cloud Function in the Wild](files/imc25-cloud.pdf). Yijing Liu, Mingxuan Liu, **Yiming Zhang#**, Baojun Liu#, Jia Zhang, Geng Hong, Haixin Duan, Min Yang, **ACM IMC 2025** (CCF-B).
- [NOKEScam: Understanding and Rectifying Non-Sense Keywords Spear Scam in Search Engines](files/usenix25.pdf). Mingxuan Liu, Yunyi Zhang, Lijie Wu, Baojun Liu, Geng Hong, **Yiming Zhang**, Hui Jiang, Jia Zhang, Haixin Duan, Min Zhang, Wei Guan, Fan Shi, Min Yang. **USENIX Security 2025** (CCF-A, Big4).
- [Invade the Walled Garden: Evaluating GTP Security in Cellular Networks](files/sp25.pdf). **Yiming Zhang**, Tao Wan, Yaru Yang, Haixin Duan, Yichen Wang, Jianjun Chen, Zixiang Wei, Xiang Li, **IEEE SP 2025**  (CCF-A, Big4).
- [Automatic Insecurity: Exploring Email Auto-configuration in the Wild](files/ndss25-email.pdf). Shushang Wen, **Yiming Zhang#**, Yuxiang Shen, Bingyu Li, Haixin Duan, Jingqiang Lin#, **NDSS 2025** (CCF-A, Big4).
- [Cross-Origin Web Attacks via HTTP/2 Server Push and Signed HTTP Exchange](files/ndss25-http2.pdf). Pinji Chen, Jianjun Chen, Mingming Zhang, Qi Wang, **Yiming Zhang**, Haixin Duan, Mingwei Xu, Haixin Duan, **NDSS 2025** (CCF-A, Big4).

## 2024

- [Into the Dark: Unveiling Internal Site Search Abused for BlackHat SEO](files/usenix24-seo.pdf). Yunyi Zhang, Mingxuan Liu, Baojun Liu, **Yiming Zhang**, Haixin Duan, Min Zhang, Hui Jiang, Yanzhe Li, Fan Shi, **USENIX Security 2024** (CCF-A, Big4).
- [Tickets or Privacy? Understand the Ecosystem of Mobile Ticket Grabbing Apps](files/usenix24-ticket.pdf). Yijing Liu, **Yiming Zhang**, Baojun Liu, Haixin Duan, Qiang Li, Mingxuan Liu, Ruixuan Li, Jia Yao, **USENIX Security 2024** (CCF-A, Big4).
- [Uncovering Security Vulnerabilities in Real-world Implementation and Deployment of 5G Messaging Services](files/wisec24.pdf). Yaru Yang, **Yiming Zhang#**, Tao Wan, Chuhan Wang, Haixin Duan#, Jianjun Chen, Yishen Li, **WiSec 2024**.
- [Understanding the Implementation and Security Implications of Protective DNS Services](files/ndss24.pdf). Mingxuan Liu*, **Yiming Zhang***, Xiang Li, Chaoyi Lu, Baojun Liu, Haixin Duan, Xiaofeng Zheng, **NDSS 2024** (CCF-A, Big4).

## Before 2024

- [Detecting and Measuring Security Risks of Hosting-Based Dangling Domains](files/sigmetrics23.pdf). Mingming Zhang, Xiang Li, Baojun Liu, Jianyu Lu, **Yiming Zhang#**, Jianjun Chen#, Haixin Duan, Shuang Hao, Xiaofeng Zheng, **SIGMETRICS 2023**.
- [Automatic Generation of Adversarial Readable Chinese Texts](files/tdsc22.pdf). Mingxuan Liu, Zihan Zhang, **Yiming Zhang**, Chao Zhang, Zhou Li, Qi Li, Haixin Duan and Donghong Sun, **TDSC 2022** (CCF-A).
- [Exploring the Characteristics and Security Risks of Emerging Emoji Domain Names](files/esorics22.pdf). Mingxuan Liu, **Yiming Zhang**, Baojun Liu, Haixin Duan, **ESORICS 2022**.
- [Ethics in Security Research: Visions, Reality, and Paths Forward](files/ethics22.pdf). **Yiming Zhang**, Mingxuan Liu, Mingming Zhang, Chaoyi Lu, Haixin Duan, **EthiCS 2022** (Best Student Paper).
- [Measuring the Deployment of 5G Security Enhancement](files/wisec22.pdf). Shiyue Nie, **Yiming Zhang**, Tao Wan, Haixin Duan, Song Li, **WiSec 2022**.
- [Detecting and Characterizing SMS Spearphising Attacks](files/acsac21.pdf). Mingxuan Liu, **Yiming Zhang**, Baojun Liu, Zhou Li, Haixin Duan, Donghong Sun, **ACSAC 2021**.
- [Rusted Anchors: A National Client-Side View of Hidden Root CAs in the Web PKI Ecosystem](files/ccs21.pdf). **Yiming Zhang**, Baojun Liu, Chaoyi Lu, Zhou Li, Haixin Duan, Jiachen Li, Zaifeng Zhang, **CCS 21** (CCF-A, Big4) [[Slides](files/CCS-21-20min.pdf)]. **Media Coverage**: [[The Register](https://www.theregister.com/2021/11/19/web_trust_certificates/)], [[Help Net Security](https://www.helpnetsecurity.com/2021/11/19/hidden-root-cas-ecosystem/)], [[APNIC BLOG](https://blog.apnic.net/2022/01/21/investigating-hidden-root-certificates-in-the-wild/)].
- [On Evaluating Delegated Digital Signing of Broadcasting Messages in 5G](files/globecom21.pdf). Hui Gao, **Yiming Zhang**, Tao Wan, Jia Zhang, Haixin Duan, **Globecom 2021**.
- [From WHOIS to WHOWAS: A Large-Scale Measurement Study of Domain Registration Privacy under the GDPR](files/ndss21.pdf). Chaoyi Lu, Baojun Liu, **Yiming Zhang**, Zhou Li, Fenglu Zhang, Haixin Duan, Ying Liu, Joann Qiongna Chen, Jinjin Liang, Zaifeng Zhang, Shuang Hao and Min Yang. **NDSS 2021** (CCF-A, Big4).
- [Lies in the Air: Characterizing Fake-base-station Spam Ecosystem in China](files/ccs20.pdf). **Yiming Zhang**, Baojun Liu, Chaoyi Lu, Zhou Li, Haixin Duan, Shuang Hao, Mingxuan Liu, Ying Liu, Dong Wang and Qiang Li, **CCS 2020** (CCF-A, Big4) [[Dataset](https://github.com/Cypher-Z/FBS_SMS_Dataset)].
- [Argot: Generating Adversarial Readable Chinese Texts](files/ijcai20.pdf). Zihan Zhang, Mingxuan Liu, Chao Zhang, **Yiming Zhang**, Zhou Li, Qi Li, Haixin Duan and Donghong Sun, **IJCAI 2020**.
- [TraffickStop: Detecting and Measuring Illicit Traffic Monetization Through Large-scale DNS Analysis](files/eurosp19.pdf). Baojun Liu, Zhou Li, Peiyuan Zong, Chaoyi Lu, Haixin Duan, Ying Liu, Sumayah Alrwais, Xiaofeng Wang, Shuang Hao, Yaoqi Jia, Yiming Zhang, Kai Chen and Zaifeng Zhang, **Euro SP 2019**.
- [教育类官网推广感染研究]. 王郁, **张一铭**, 张甲, 段海新, **通信学报 2018**.


# 🎖 Honors and Awards
- *2026*, NDSS Distinguished Paper Award.
- *2025*, ACM SIGSAC China Rising Star, ACM SIGSAC.
- *2022*, Shuimu Tsinghua Scholar, Tsinghua University. 
- *2022*, Outstanding Graduate of Computer Science and Technology, Tsinghua University.
- *2022*, Best Student Paper Award, EthiCS 22 (Euro SP Workshop).
- *2018*, Tsinghua-Samsung Scholarship, Tsinghua University.
- *2016*, National Scholarship.

# 📖 Educations
- *2017.08 - 2022.06*, Ph.D., Department of Computer Science and Technology, Tsinghua University. 
- *2013.08 - 2017.06*, B.Sc., Department of Physics (Fundamental Science of Mathematics and Physics), Tsinghua University. 

# 💬 Invited Talks
- *2025.06*， 5G Security Research, Shenzhen, China.
- *2025.05*, Invade the Walled Garden: Evaluating GTP Security in Cellular Networks (oral presentation at IEEE SP 2025), San Francisco, USA.
- *2024.08*, Into the Dark: Unveiling Internal Site Search Abused for BlackHat SEO (oral presentation at USENIX 2024), Philadelphia, USA.
- *2024.06*, 5G security from a network evolution perspective: practical challenges and research progress, USTC, Hefei, China.
- *2024.02*, Understanding the Implementation and Security Implications of Protective DNS Services (oral presentation at NDSS 2024), San Diego, USA.
- *2023.05*, Security Challenges and Solutions in HTTPS Deployments, APNIC ISIF Project, Beijing, China.
- *2021.11*, Rusted Anchors: A National Client-Side View of Hidden Root CAs in the Web PKI Ecosystem (oral presentation at CCS 2021). Online.
- *2021.06*, Ethics in Cybersecurity and Network Measurement Research, Inforsec, Beijing, China.
- *2020.11*, Lies in the Air: Characterizing Fake-base-station Spam Ecosystem in China (oral presentation at CCS 2020). Online.

# 📝 Services
- Technical Program Committee, ACM IMC 2026 
- Artificial Evaluate Committee, NDSS 2025-2027
- Artificial Evaluate Committee, USENIX Security 2025
- Artificial Evaluate Committee, CoNEXT 2023
- Technical Program Committee, Securecomm 2023
