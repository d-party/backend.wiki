# modelsの可視化

django-extensionsによるモデル可視化に対応しています。

## 可視化方法

graph_modelsコマンドを入力します

```
 docker-compose exec django poetry run python manage.py graph_models -a -g -o my_project_visualized.png
```
成功すれば以下のようなモデル構造の可視化が行われます。
![my_project_visualized](https://user-images.githubusercontent.com/32987034/169029407-ffa22782-846f-44c6-9f5f-946858a3bc39.png)
