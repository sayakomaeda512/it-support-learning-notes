IT & Technical Support Glossary (Personal Notes)

A personal reference guide covering core terminology in APIs, Linux/CLI, Databases, and Cloud Infrastructure.

**1. Development & Collaboration (開発・管理の基本)**

• Repository (リポジトリ): A dedicated project folder in the cloud (e.g., on GitHub) that stores code, configuration files, and documentation (README.md), along with its change history. (クラウド上のプロジェクト専用フォルダ)
• Git (ギット): A version control tool that records who changed what and when in your code, allowing you to safely revert mistakes. (コードの変更履歴を記録するタイムマシン)
• README.md: The front-page manual of a GitHub repository written in Markdown format, explaining what the project does and how to run it. (リポジトリの表紙になる説明書)

2. Interfaces & Data Formats (操作画面とデータの形)

• CLI (Command Line Interface): Operating a computer or tool by typing text commands into a terminal (like Bash or zsh) rather than clicking icons with a mouse (GUI). (マウスを使わず黒い画面に文字を打って操作する方法)
• API (Application Programming Interface): A dedicated "service window" that allows one program to send requests (like "fetch data" or "create user") to another service automatically. (プログラム同士が会話するための注文窓口)
• JSON (JavaScript Object Notation): A lightweight, human-readable text format ({"key": "value"}) used as the standard language for sending and receiving data via APIs. (APIのやり取りで使われる、整理されたメモ書き形式)

3. Infrastructure & Deployment (サーバー・環境構築)

• Container / Docker (コンテナ / ドッカー): A lightweight, isolated box that packages an application together with all the libraries it needs so it runs the exact same way on any computer. (アプリと必要な道具を丸ごと詰めた「引っ越し用コンテナ」)
• Deploy (デプロイ): Placing code or an application onto a server so that users can actually access and use it. (作ったプログラムを本番サーバーに配置して使える状態にすること)
• Environment Variable (環境変数): Configuration values (such as API_KEY or BW_SESSION) stored outside the code in the OS environment so sensitive passwords aren't hardcoded in scripts. (コードに直接書きたくないパスワードなどをOS側に隠して持たせる設定値)

4. Databases & Monitoring (データベース・監視・運用)

• Relational Database / SQL (リレーショナルDB): A database that stores information in structured tables (rows and columns, like Excel) and uses SQL (Structured Query Language) to search and combine them. (Excelの表のようにデータを整理して保管する倉庫)
• Webhook (ウェブフック): A "reverse API" where a server automatically sends a real-time notification to another URL as soon as an event happens (e.g., "payment completed"). (何か起きた瞬間にサーバー側から自動でお知らせを送ってくる仕組み)
• SLA (Service Level Agreement): A formal promise to a customer regarding service reliability (e.g., 99.9% uptime) or how fast support will respond to a ticket. (お客様と約束した「対応スピードや稼働率の基準」)
