## **IT & Technical Support Glossary (個人用IT用語ノート)**


## **📌 Overview / 学習の目的**

* To build a solid foundation in APIs, Linux/CLI, databases, and cloud infrastructure from a technical support and automation engineering perspective, I compiled this personal glossary translating core terminology into plain English and intuitive Japanese analogies.
* This repository serves as a structured reference guide to bridge my background in Linux/Python system troubleshooting with modern SaaS, cloud, and developer support environments.
* テクニカルサポートおよび自動化エンジニアの視点から、API、Linux/CLI、データベース、クラウドインフラの基礎を固めるため、現場でよく使われる重要用語を平易な英語と直感的な日本語のイメージで整理しました。これまでのLinux・Pythonを用いたシステム解析の経験を、モダンなSaaSやクラウド環境の運用・サポートへ繋げるための学習ノートです。
* Focus Areas: APIs & Web Protocols (REST, JSON, Webhook) / Linux & CLI (Bash, Environment Variables) / Databases (SQL, Relational DB) / Cloud & Deployment (Docker, SLA)

<br>


## **📂 Core Terminology / 基本用語一覧**


**1. Development & Version Control / 開発・管理の基本**

* Repository (git / GitHub)
	* A dedicated project folder in the cloud that stores source code, configuration files, and documentation (README.md), along with its complete change history.
	* プログラムのコードや説明書（README.md）、変更履歴をまとめて保管する「クラウド上のプロジェクト専用フォルダ」。
* Git (git)
	* A distributed version control tool that records who changed what and when in your code, allowing you to safely track updates and revert mistakes.
	* 「誰が・いつ・どこを変えたか」を記録し、いつでも過去の状態に戻せるコードの履歴管理ツール。
* README.md (Markdown)
	* The front-page manual of a repository written in Markdown format, explaining the project's purpose, structure, and usage instructions.
	* リポジトリの表紙になる説明書（いま表示されているこのページ）。  
<br>




	


**2. Interfaces & Data Formats / 操作画面とデータの形**

* CLI (Command Line Interface)
	* Operating a computer or tool by typing text commands into a terminal (bash, zsh) rather than clicking icons in a graphical interface (GUI).
	* マウスで画面をクリックする（GUI）のではなく、黒い画面（ターミナル）に文字のコマンドを打ち込んで操作する方法。
* API (Application Programming Interface)
	* A dedicated service interface that allows different software applications to communicate and exchange data automatically via requests and responses.
	* プログラム同士が会話するための「注文窓口（レストランのウェイター役）」。
* JSON (JavaScript Object Notation)
  * A lightweight, human-readable text format ({"key": "value"}) widely used as the standard payload structure for sending and receiving data over APIs.
	* APIの通信で使われる、人間にもプログラムにも読みやすい整理されたデータ形式。

<br>

**3. Infrastructure & Security / サーバー・環境・認証**

* Container / Docker (docker)
	* A lightweight, isolated package that bundles an application together with its dependencies so it runs consistently across any computing environment.
	* アプリ本体と必要なライブラリを1つの箱にまとめ、どのパソコンやサーバーでも同じように動かせる「引っ越し用コンテナ」。
* Deploy (Deployment)
	* Releasing and placing code or an application onto a server environment so that end users or systems can access and use it.
	* 作ったプログラムを本番サーバーに配置して、実際に稼働・利用できる状態にすること。
* Environment Variable (export KEY=value)
	* Configuration values (such as API_KEY or BW_SESSION) stored outside the source code in the OS environment to keep sensitive credentials secure.
	* コードの中に直接書きたくないパスワードやAPIキーを、OS側に安全に持たせておく設定値。

<br>


**4. Databases & Support Operations / DB・監視・サポート運用**

* Relational Database & SQL (SELECT, JOIN)
	* A database system that organizes data into structured tables (rows and columns) and uses SQL (Structured Query Language) to query, filter, and combine records.
	* 表形式（行と列）でデータを整理して保管する倉庫と、そこからデータを検索・抽出するための言語（SQL）。
* Webhook (HTTP POST)
	* An event-driven mechanism where a server automatically sends a real-time HTTP notification to a specified URL as soon as an event occurs.
	* こちらから定期的に聞きに行くのではなく、イベントが起きた瞬間にサーバー側から自動でお知らせを送ってくる仕組み。
* SLA (Service Level Agreement)
  * A formal commitment between a service provider and a customer defining expected system uptime (e.g., 99.9%) and maximum support response times.
	• お客様と約束した「サポートの返信スピードやシステム稼働率の基準」。
