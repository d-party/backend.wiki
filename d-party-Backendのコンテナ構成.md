# d-party-Backendのコンテナ構成

## 概要

d-party-Backendは以下の主要技術によって構成されています。

- ウェブサーバー
  - [nginx](https://www.nginx.com/)
- データベース
  - [MySQL](https://www.mysql.com/jp/)
- KVS
  - [Redis](https://redis.io/)
- ウェブアプリケーション
  - [Python](https://www.python.org/) ( 3.10^ )
  - django( 4.0^ )
  - channels
  - gunicorn
  - uvicorn
  - poetry

d-party-Backendでは1ディレクトがそれぞれのコンテナに相当します。
また実質的に開発対象のコンテナはdjangoコンテナのみになります。

![docker-channels-book](https://user-images.githubusercontent.com/32987034/162211173-2a6b154f-9eff-4de1-b0a9-6bc235fe9687.png)

