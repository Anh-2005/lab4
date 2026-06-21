# Lab 4 - AIoT Forecasting va Predictive Analytics

Repository: https://github.com/Anh-2005/lab4.git

Project nay hien thuc pipeline du bao va phan tich du doan cho du lieu AIoT dua tren bo du lieu UCI Appliances Energy Prediction. Ket qua khong chi la gia tri du bao, ma con gom risk level, recommendation va FastAPI endpoint `/forecast`.

## Muc tieu

- Xay dung pipeline forecast cho chuoi thoi gian IoT.
- Tao lag features va rolling features tu du lieu cam bien.
- So sanh baseline forecasting voi mo hinh machine learning.
- Luu metric, forecast log, bieu do va model da train.
- Cung cap API du bao bang FastAPI.

## Khac gi so voi Lab 3?

- Lab 3 hoi: he thong co dang bat thuong khong?
- Lab 4 hoi: gia tri sap toi co the la bao nhieu va rui ro van hanh la gi?

Luon xu ly chinh:

```text
UCI Appliances telemetry
-> time-series feature engineering
-> lag / rolling features
-> chronological train/test split
-> baseline forecasting
-> ML forecasting
-> forecast_value
-> risk_level
-> recommendation
-> forecast_log.csv
-> API /forecast
```

## Dataset

Dataset public: UCI Appliances Energy Prediction

- Dataset page: https://archive.ics.uci.edu/dataset/374/appliances+energy+prediction
- Target: `Appliances`
- Chu ky do: 10 phut/lan
- Neu co Internet, chay `python src\download_data.py` de tai `energydata_complete.csv`.
- Neu khong co Internet, project dung `data/sample_energydata_complete.csv`.

## Cau truc thu muc

```text
lab4_aiot_forecasting_predictive_analytics_uci_appliances/
|-- data/
|-- diagrams/
|-- figures/
|-- models/
|-- notebooks/
|-- outputs/
|-- src/
|   |-- app.py
|   |-- download_data.py
|   |-- plot_results.py
|   |-- test_api.py
|   |-- test_api_local.py
|   |-- train_forecast.py
|   `-- utils.py
|-- requirements.txt
`-- run_all.py
```

## Thu vien chinh

- pandas, numpy
- scikit-learn
- matplotlib
- fastapi, uvicorn
- requests
- jupyter

## Cai dat

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

## Chay pipeline

```powershell
python src\download_data.py
python src\train_forecast.py
python src\plot_results.py
python src\test_api_local.py
```

Hoac chay tat ca bang script tong hop:

```powershell
python run_all.py
```

## Chay notebook

```powershell
jupyter notebook notebooks\01_forecasting_predictive_analytics.ipynb
```

## Deploy FastAPI

```powershell
uvicorn src.app:app --reload
```

Mo:

```text
http://127.0.0.1:8000/docs
```

Test endpoint khi API dang chay:

```powershell
python src\test_api.py
```

## Ket qua dau ra

Sau khi chay pipeline, cac file ket qua duoc tao trong:

- `outputs/forecast_metrics.json`: metric danh gia mo hinh.
- `outputs/forecast_log.csv`: log du bao, risk level va recommendation.
- `figures/`: cac bieu do phan tich va so sanh du bao.
- `models/`: model da train va cac file lien quan.

## Checklist hoan thanh

- Notebook chay het khong loi.
- Co `outputs/forecast_metrics.json`.
- Co `outputs/forecast_log.csv`.
- Co it nhat 3 bieu do trong `figures/`.
- API `/health` tra ve `model_loaded: true`.
- API `/forecast` tra ve `predicted_value`, `risk_level`, `recommendation`, `safety_note`.
