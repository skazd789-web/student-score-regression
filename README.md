# Student Score Regression

Ung dung hoi quy tuyen tinh su dung scikit-learn, ipywidgets, Voila va Render.

## Huong dan chay cuc bo

```bash
python -m training.generate_data
python -m training.train_model
voila app.ipynb --no-browser --port=8866
```

## Deploy len Render

Tao service bang Blueprint de Render doc cau hinh trong `render.yaml`. Neu tao
Web Service thu cong, chon Python 3.11.11, Build Command
`pip install -r requirements.txt` va Start Command:

```bash
voila app.ipynb --no-browser --Voila.ip=0.0.0.0 --Voila.port=$PORT
```
