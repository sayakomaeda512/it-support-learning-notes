**📚 IT & Technical Support Glossary (個人用IT用語ノート)**


**📌 Overview / まとめの目的**

To strengthen my foundation in cloud infrastructure, APIs, databases, and technical support operations, I compiled this personal glossary translating core engineering terminology into plain English and everyday Japanese analogies.
クラウドインフラ、API、データベース、テクニカルサポート業務の基礎を固めるため、現場でよく使われる重要用語を「直感的なイメージ」と「日英バイリンガル解説」で整理した個人用学習ノートです。
• Focus Areas: API & Web Protocols / Linux & CLI / Databases (SQL) / Cloud & DevOps



**📂 Category 1: Development & Collaboration / 開発・管理の基本**

• Repository (リポジトリ)
	• A dedicated project folder in the cloud (e.g., on GitHub) that stores code, configuration files, and documentation (README.md), along with its change history.
	• プログラムのコードや説明書（README.md）、変更履歴をまとめて保管する「クラウド上のプロジェクト専用フォルダ」。
• Git (ギット)
	• A version control tool that records who changed what and when in your code, allowing you to safely revert mistakes.
	• 「誰が・いつ・どこを変えたか」を記録し、いつでも過去の状態に戻せるコードのタイムマシン。
• README.md
	• The front-page manual of a GitHub repository written in Markdown format, explaining what the project does and how to run it.
	• リポジトリの表紙になる説明書（いま見ているこのページ）。

💻 Category 2: Interfaces & Data Formats / 操作画面とデータの形

• CLI (Command Line Interface)
	• Operating a computer or tool by typing text commands into a terminal (like Bash or zsh) rather than clicking icons with a mouse (GUI).
	• マウスで画面をクリックする（GUI）のではなく、黒い画面（ターミナル）に文字のコマンドを打ち込んで操作する方法。
• API (Application Programming Interface)
	• A dedicated "service window" that allows one program to send requests (like "fetch data" or "create user") to another service automatically.
	• プログラム同士が会話するための「注文窓口（レストランのウェイター役）」。
• JSON (JavaScript Object Notation)
	• A lightweight, human-readable text format ({"key": "value"}) used as the standard language for sending and receiving data via APIs.
	• APIの通信で使われる、人間にもプログラムにも読みやすい「整理されたメモ書き形式」。

🚀 Category 3: Infrastructure & Security / サーバー・環境・認証

• Container / Docker (コンテナ / ドッカー)
	• A lightweight, isolated box that packages an application together with all the libraries it needs so it runs the exact same way on any computer.
	• アプリ本体と必要な道具を丸ごと1つの箱に詰めて、どのパソコンでも同じように動かせる「引っ越し用コンテナ」。
• Deploy (デプロイ)
	• Placing code or an application onto a server so that users can actually access and use it.
	• 作ったプログラムを本番サーバーに配置して、実際に使える状態にすること。
• Environment Variable (環境変数)
	• Configuration values (such as API_KEY or BW_SESSION) stored outside the code in the OS environment so sensitive passwords aren't hardcoded in scripts.
	• コードの中に直接書きたくないパスワードやAPIキーを、OS側に隠して持たせておく設定値。

🗄️ Category 4: Databases & Support Operations / DB・監視・サポート運用

• Relational Database / SQL (リレーショナルDB)
	• A database that stores information in structured tables (rows and columns, like Excel) and uses SQL (Structured Query Language) to search and combine them.
	• Excelの表のようにデータを整理して保管する倉庫と、そこからデータを検索・抽出するための共通言語（SQL）。
• Webhook (ウェブフック)
	• A "reverse API" where a server automatically sends a real-time notification to another URL as soon as an event happens (e.g., "payment completed").
	• こちらから聞きに行くのではなく、何かイベントが起きた瞬間にサーバー側から自動でお知らせを送ってくる仕組み。
• SLA (Service Level Agreement)
	• A formal promise to a customer regarding service reliability (e.g., 99.9% uptime) or how fast support will respond to a ticket.
	• お客様と約束した「サポートの返信スピードやシステム稼働率の基準」。
