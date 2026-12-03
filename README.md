<!-- ───────────────────────────── HEADER ───────────────────────────── -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&height=220&color=0:0F2027,50:203A43,100:2C5364&text=Makuach%20Teny%20Gatluak&fontColor=ffffff&fontSize=52&fontAlignY=36&desc=Full-stack%20%C2%B7%20Machine%20Learning%20%C2%B7%20Data%20Science&descAlignY=58&descSize=18&animation=fadeIn" width="100%" alt="Makuach Teny Gatluak"/>
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=21&duration=2800&pause=900&color=38BDF8&center=true&vCenter=true&width=700&lines=Computer+Science+%40+Tufts+University;Wrote+a+32-bit+virtual+machine+in+C;CNNs%2C+RNNs+and+LSTMs+in+Python;Offline-first+apps+that+sync+over+bad+networks;Reading+packets%2C+disassembly+and+stack+traces" alt="Computer Science at Tufts. Systems, machine learning, full-stack."/>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/teny-makuach-4626a523b/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:tenymakuach@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
  <a href="https://x.com/m_tenyg"><img src="https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white" alt="X"/></a>
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=makuachteny&label=Profile%20views&color=38BDF8&style=flat-square" alt="Profile views"/>
  <img src="https://img.shields.io/github/followers/makuachteny?label=Followers&style=flat-square&color=38BDF8&labelColor=0F172A" alt="Followers"/>
</p>

<br/>

<!-- ───────────────────────────── WHOAMI ───────────────────────────── -->
```console
$ whoami
makuach teny gatluak  ·  computer science @ tufts university

$ cat focus.txt
systems programming     C, x86-64, memory layout, virtual machines
machine learning        computer vision, sequence models, forecasting
distributed data        offline-first replication, sync, conflict handling
security                packet analysis, intrusion detection, reverse engineering

$ ls ~/learning
deep-neural-networks/  databases/  servers/  data-structures-and-algorithms/
```

<!-- ───────────────────────────── SYSTEMS ───────────────────────────── -->
## ⚙️ Under the hood

Systems and CS fundamentals I've built from scratch.

| Project | What it does | Built with |
|---|---|---|
| **Universal Machine** | A 32-bit virtual machine: 8 registers, segmented memory and a 14-instruction ISA, profiled and tuned for speed | `C` `gdb` |
| **UM assembly calculator** | A stack-based RPN calculator written in assembly that runs on the VM above | `UM assembly` |
| **Lossy image compressor** | Converts RGB to component video, applies a discrete cosine transform on 2×2 blocks, quantizes, and bit-packs each block into a 32-bit codeword | `C` |
| **Cache-locality study** | Image rotations over row-major, column-major and blocked arrays to measure how memory layout drives cache misses | `C` |
| **Binary bomb** | Reverse-engineered an x86-64 binary phase by phase from its disassembly | `x86-64` `gdb` |
| **zap** | File compressor using Huffman coding: builds the tree, serializes it, encodes to a bitstream and back | `C++` |
| **gerp** | `grep`-style search that indexes a whole directory tree into a custom hash table for fast word lookups | `C++` |
| **Network intrusion alarm** | Sniffs live traffic or reads pcaps and flags NULL, FIN and Xmas scans, Nikto, and credentials sent in plaintext | `Python` `Scapy` |

<sub>Coursework, so the code stays private under the course policy. Happy to walk through any of it.</sub>

<!-- ───────────────────────────── ML ───────────────────────────── -->
## 🧠 Machine learning

<table>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/makuachteny/PneumoScan">PneumoScan</a></h4>
      <sub>CNN that classifies chest X-rays for pneumonia, with a transfer-learning variant. Served through a FastAPI prediction endpoint to a React front end.</sub><br/><br/>
      <img src="https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white" alt="TensorFlow"/>
      <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI"/>
      <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React"/>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/makuachteny/Nuer-English_Translation">Nuer–English Translation</a></h4>
      <sub>Sequence-to-sequence RNN with word embeddings and bidirectional GRUs, built for Nuer, a language with almost no digital training text.</sub><br/><br/>
      <img src="https://img.shields.io/badge/Keras-D00000?style=flat-square&logo=keras&logoColor=white" alt="Keras"/>
      <img src="https://img.shields.io/badge/NLP-0F172A?style=flat-square" alt="NLP"/>
      <img src="https://img.shields.io/badge/Seq2seq-0F172A?style=flat-square" alt="Seq2seq"/>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/makuachteny/Air_Quality_Forecasting">Air Quality Forecasting</a></h4>
      <sub>LSTM that forecasts PM2.5 in Beijing from weather data, with sine/cosine encodings for daily and weekly cycles.</sub><br/><br/>
      <img src="https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white" alt="TensorFlow"/>
      <img src="https://img.shields.io/badge/Time%20series-0F172A?style=flat-square" alt="Time series"/>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/makuachteny/sentiment_analysis">Sentiment Analysis</a></h4>
      <sub>Benchmarks classical models against deep learning on the same text classification task.</sub><br/><br/>
      <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white" alt="scikit-learn"/>
      <img src="https://img.shields.io/badge/NLP-0F172A?style=flat-square" alt="NLP"/>
    </td>
  </tr>
</table>

<!-- ───────────────────────────── SOFTWARE ───────────────────────────── -->
## 🧩 Software engineering

<table>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://tamamhealth.org">TamamHealth</a></h4>
      <sub>Offline-first records platform. Each browser runs PouchDB and replicates to CouchDB when a connection returns, with field-level encryption per organization and role-based access.</sub><br/><br/>
      <img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js"/>
      <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript"/>
      <img src="https://img.shields.io/badge/CouchDB-E42528?style=flat-square&logo=apachecouchdb&logoColor=white" alt="CouchDB"/>
      <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker"/>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/makuachteny/Findmytrial">FindMyTrial</a></h4>
      <sub>Two-sided platform that matches patients to clinical trials and gives research teams a recruiting pipeline.</sub><br/><br/>
      <img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js"/>
      <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript"/>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/makuachteny/cultureflow">CultureFlow</a></h4>
      <sub>Events platform for discovering, hosting and managing community gatherings.</sub><br/><br/>
      <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript"/>
      <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React"/>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/makuachteny/AfyaChapChap">AfyaChapChap</a></h4>
      <sub>Cross-platform telehealth mobile app.</sub><br/><br/>
      <img src="https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white" alt="Flutter"/>
      <img src="https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white" alt="Dart"/>
    </td>
  </tr>
</table>

<!-- ───────────────────────────── STACK ───────────────────────────── -->
## 🛠️ Toolbox

<p align="center">
  <b>Languages</b><br/><br/>
  <img src="https://skillicons.dev/icons?i=c,cpp,py,ts,js,r,dart&perline=7" alt="C, C++, Python, TypeScript, JavaScript, R, Dart"/>
  <br/>
  <img src="https://img.shields.io/badge/x86--64%20Assembly-0F172A?style=for-the-badge&logo=intel&logoColor=38BDF8" alt="x86-64 Assembly"/>
  <img src="https://img.shields.io/badge/SQL-0F172A?style=for-the-badge&logo=postgresql&logoColor=38BDF8" alt="SQL"/>
</p>

<p align="center">
  <b>Systems &amp; tooling</b><br/><br/>
  <img src="https://skillicons.dev/icons?i=linux,bash,docker,git,github,vscode&perline=6" alt="Linux, Bash, Docker, Git, GitHub, VS Code"/>
  <br/>
  <img src="https://img.shields.io/badge/GDB-0F172A?style=for-the-badge&logo=gnu&logoColor=38BDF8" alt="GDB"/>
  <img src="https://img.shields.io/badge/Make-0F172A?style=for-the-badge&logo=cmake&logoColor=38BDF8" alt="Make"/>
  <img src="https://img.shields.io/badge/Wireshark-0F172A?style=for-the-badge&logo=wireshark&logoColor=38BDF8" alt="Wireshark"/>
</p>

<p align="center">
  <b>Machine learning &amp; data</b><br/><br/>
  <img src="https://skillicons.dev/icons?i=pytorch,tensorflow,sklearn&perline=3" alt="PyTorch, TensorFlow, scikit-learn"/>
  <br/>
  <img src="https://img.shields.io/badge/NumPy-0F172A?style=for-the-badge&logo=numpy&logoColor=38BDF8" alt="NumPy"/>
  <img src="https://img.shields.io/badge/pandas-0F172A?style=for-the-badge&logo=pandas&logoColor=38BDF8" alt="pandas"/>
  <img src="https://img.shields.io/badge/Jupyter-0F172A?style=for-the-badge&logo=jupyter&logoColor=38BDF8" alt="Jupyter"/>
</p>

<p align="center">
  <b>Web, databases &amp; cloud</b><br/><br/>
  <img src="https://skillicons.dev/icons?i=react,nextjs,nodejs,fastapi,tailwind,flutter,postgres,mysql,mongodb,firebase,vercel&perline=11" alt="React, Next.js, Node.js, FastAPI, Tailwind, Flutter, PostgreSQL, MySQL, MongoDB, Firebase, Vercel"/>
  <br/>
  <img src="https://img.shields.io/badge/CouchDB-0F172A?style=for-the-badge&logo=apachecouchdb&logoColor=38BDF8" alt="CouchDB"/>
  <img src="https://img.shields.io/badge/DigitalOcean-0F172A?style=for-the-badge&logo=digitalocean&logoColor=38BDF8" alt="DigitalOcean"/>
</p>

<!-- ───────────────────────────── STATS ───────────────────────────── -->
## 📈 Activity

<p align="center">
  <img src="https://streak-stats.demolab.com?user=makuachteny&theme=tokyonight&hide_border=true&background=0D1117&ring=38BDF8&fire=38BDF8&currStreakLabel=38BDF8" height="170" alt="GitHub streak"/>
</p>

<p align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=makuachteny&theme=github_dark" width="100%" alt="Contribution summary"/>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/makuachteny/Makuachteny/output/github-snake-dark.svg"/>
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/makuachteny/Makuachteny/output/github-snake.svg"/>
    <img src="https://raw.githubusercontent.com/makuachteny/Makuachteny/output/github-snake-dark.svg" width="100%" alt="Snake eating my contributions"/>
  </picture>
</p>

<p align="center">
  <sub>Open to internships, research and interesting systems problems · <a href="mailto:tenymakuach@gmail.com">tenymakuach@gmail.com</a></sub>
</p>

<img src="https://capsule-render.vercel.app/api?type=waving&height=120&section=footer&color=0:2C5364,50:203A43,100:0F2027" width="100%" alt=""/>
