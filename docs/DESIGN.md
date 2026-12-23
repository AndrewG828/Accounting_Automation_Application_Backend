# Design

- `server.js`, `routes/`, `models/`: Express API under `/api` (`user`, `client`, `bank-record`) with Sequelize on PostgreSQL, configured by `DB_*` variables. The schema is synced with `alter: true` at startup.
- `sorting_service/transaction.py`: Flask service on port 5001. A TF-IDF and linear SVM pipeline predicts an account from the description and amount sign; rows below 0.9 confidence are dropped.
- The API calls the service at `http://localhost:5001/predict` and stores raw and predicted rows as JSONB.
- `data_generation.py` creates synthetic training data for `svm_model_training.py`.
- Login returns no session or token, and routes do not require one.
