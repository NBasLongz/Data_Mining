# CS313 - Dự Đoán Độ Phổ Biến Bài Báo Khoa Học (Citations)

Dự án này nhằm dự đoán độ phổ biến của các bài báo nghiên cứu bằng cách thu thập và phân tích metadata từ nhiều nguồn khác nhau, bao gồm arXiv, Google Scholar, Hugging Face và Semantic Scholar.

**Dataset**: [Google Drive](https://drive.google.com/drive/folders/1ZCR9uN_JuNhNj3KJ7bV3jaIl5R5-rDOt?usp=drive_link)

---

## 📁 Cấu Trúc Dự Án

```
Data_Mining/
│
├── 📂 scraper/              # Các module thu thập dữ liệu
│   ├── arxiv_scraper.py     # Scraper cho arXiv
│   ├── ggs_scraper.py       # Scraper cho Google Scholar
│   ├── hf_scraper.py        # Scraper cho Hugging Face
│   ├── ss_scraper.py        # Scraper cho Semantic Scholar
│   └── venue_scraper.py     # Scraper cho thông tin venue
│
├── 📂 scripts/              # Scripts xử lý và pipeline
│   ├── pipeline.py          # Pipeline chính để crawl dữ liệu
│   ├── data_preprocessing.py # Tiền xử lý dữ liệu
│   ├── merge_features.py    # Merge các features
│   └── check_validity.py    # Kiểm tra tính hợp lệ dữ liệu
│
├── 📂 notebooks/            # Jupyter notebooks phân tích
│   ├── eda.ipynb           # Exploratory Data Analysis
│   ├── model.ipynb         # Training và evaluation model
│   ├── data_preprocessing.ipynb  # Tiền xử lý dữ liệu
│   ├── text_embedding.ipynb      # Text embedding
│   ├── embeddingv2.ipynb        # Version 2 của embedding
│   ├── bertopic.ipynb           # Topic modeling với BERTopic
│   ├── ranking_extraction.ipynb # Trích xuất ranking
│   └── data.ipynb              # Tổng quan dữ liệu
│
├── 📂 backend/              # Backend API
│   ├── main.py             # FastAPI server
│   ├── inference.py        # Model inference
│   └── models/             # Trained models
│
├── 📂 frontend/             # Frontend Next.js
│   ├── app/                # Next.js app directory
│   ├── components/         # React components
│   └── lib/                # Utilities và types
│
├── 📂 data/                 # Dữ liệu (không track trong git)
│   ├── processed.json      # Papers đã xử lý
│   └── progressing.json    # Papers đang xử lý
│
├── 📄 requirements.txt      # Python dependencies
└── 📄 README.md            # Documentation
```

---

## 🚀 Bắt Đầu

### Yêu Cầu Hệ Thống

- **Python**: 3.10 hoặc cao hơn
- **Google Chrome**: Cho Selenium-based scraping
- **ChromeDriver**: Phiên bản tương thích với Chrome browser
- **Node.js**: 18+ (cho frontend)

### Cài Đặt

1. **Clone repository:**
   ```bash
   git clone https://github.com/NBasLongz/Data_Mining.git
   cd Data_Mining
   ```

2. **Cài đặt Python dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

3. **Cài đặt frontend dependencies (nếu chạy web app):**
   ```bash
   cd frontend
   npm install
   ```

---

## 📊 Pipeline Sử Dụng

### 1. Thu Thập Dữ Liệu (Data Crawling)

Chạy pipeline để scrape papers từ arXiv (thiết lập năm phù hợp):

```bash
python scripts/pipeline.py
```

**Tính năng:**
- **arXiv Scraper**: Metadata (title, authors, abstract, categories, submission history)
- **Google Scholar**: Citation counts, citations over years, author statistics
- **Hugging Face**: GitHub stars, upvotes
- **Semantic Scholar**: Citation và reference details

**Output:**
- Papers được lưu trong thư mục `data/` dưới dạng JSON files
- Logs: `arxiv.log`, `google_scholar.log`, etc.
- Pipeline tự động resume nếu bị gián đoạn

**Lưu ý:**
- Nếu gặp CAPTCHA từ Google Scholar, giải quyết thủ công và nhấn Enter để tiếp tục
- Đảm bảo ChromeDriver version khớp với Chrome browser

### 2. Khám Phá và Tiền Xử Lý Dữ Liệu (EDA & Preprocessing)

**Notebooks:**
- [`notebooks/eda.ipynb`](notebooks/eda.ipynb) - Phân tích dữ liệu khám phá
- [`notebooks/data_preprocessing.ipynb`](notebooks/data_preprocessing.ipynb) - Tiền xử lý dữ liệu
- [`notebooks/text_embedding.ipynb`](notebooks/text_embedding.ipynb) - Tạo embeddings cho text features

### 3. Training Model

**Notebook:** [`notebooks/model.ipynb`](notebooks/model.ipynb)

**Quy trình:**
- Split dataset: 80% training, 20% testing
- Feature scaling: StandardScaler
- Models: Linear Regression, Random Forest, XGBoost

**Metrics đánh giá:**
- R² Score
- RMSE (Root Mean Squared Error)
- MAE (Mean Absolute Error)

**Kết quả:** Random Forest Regressor đạt hiệu suất tốt nhất

### 4. Web Application

**Backend (FastAPI):**
```bash
cd backend
uvicorn main:app --reload
```

**Frontend (Next.js):**
```bash
cd frontend
npm run dev
```

Truy cập: `http://localhost:3000`

---

## 📈 Kế Hoạch Phát Triển

- [ ] Thu thập thêm dữ liệu
- [ ] Áp dụng sequence models (RNN, LSTM)
- [ ] Cải thiện text embeddings (BERT, SciBERT)
- [ ] Dự đoán cho nhiều năm tương lai
- [ ] Feature importance analysis
- [ ] Tối ưu hóa model hyperparameters
- [ ] Thêm visualizations cho web app

---

## 🛠️ Troubleshooting

**ChromeDriver issues:**
- Tải ChromeDriver phù hợp với phiên bản Chrome: [ChromeDriver Downloads](https://chromedriver.chromium.org/)
- Đảm bảo ChromeDriver nằm trong system PATH

**CAPTCHA:**
- Giải CAPTCHA thủ công khi được yêu cầu
- Pipeline sẽ tự động tiếp tục sau khi CAPTCHA được giải quyết

**Memory errors:**
- Giảm batch size trong pipeline
- Tăng swap space (Linux/Mac)

---

## 👥 Contributors

Data Mining Team

## 📝 License

MIT License