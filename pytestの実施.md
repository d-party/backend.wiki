# pytestの実施

## 概要

d-party Backend ではDjangoコンテナに対して、***pytestによるテスト***と、***GitHub Actions***を用いたCIを提供しています。

`tests.py`を各Djangoの各アプリに配置しており、pytest実行時に自動的に収集されてテストが行われます。

## テストの実行

Djangoコンテナ内でpoetryにインストールしたpytestコマンドを実行することでテストを実施できます。

```bash
docker-compose exec django bash
poetry run pytest
```

また、コンテナの外からでも以下のコマンドを用いることで、pytestを実施するすることができます。

```bash
docker-compose exec django poetry run pytest
```

## 追加ライブラリ

pytest関連のutilライブラリをコンテナ内に導入しており、より詳細にテスト結果を取得可能です。

### pytest-cov

カバレッジ測定を行うためにpython-covをインストールしています。
`--cov`オプションをつけて実行してください。

```bash
docker-compose exec django poetry run pytest --cov
```

### pytest-profiling

パフォーマンスの確認を行うために[pytest-profiling](https://pypi.org/project/pytest-profiling/)をインストールしています。
`--cov`オプションをつけて実行してください。

```bash
docker-compose exec django poetry run pytest --profile-svg
```