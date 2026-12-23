---
name: verify
description: Run the Express API, the Python classifier and a throwaway Postgres, then upload, classify and export a real CSV. Use to prove any backend or model change works.
---

# Verify

`npm test` is a placeholder that always fails and `tests/test.js` is empty, so driving the app is the check.

## Setup

Needs Node, `uv` and PostgreSQL server binaries (`apt-get install postgresql`).

```bash
npm ci
uv venv --python 3.10 /tmp/acc-venv
VIRTUAL_ENV=/tmp/acc-venv uv pip install -r sorting_service/requirements.txt scikit-learn==1.6.1
```

`scikit-learn==1.6.1` matches the version that saved `transaction_classifier.pkl`.

## Drive

From the repo root. This uses its own database, never the one in `.env`. Ports 5001, 8001 and 55432 must be free.

```bash
PGBIN=${PGBIN:-$(ls -d /usr/lib/postgresql/*/bin | tail -1)}
D=$(mktemp -d /tmp/pgverify.XXXXXX)
$PGBIN/initdb -D $D/data -U postgres --auth=trust >/dev/null
$PGBIN/pg_ctl -D $D/data -o "-p 55432 -k $D" -l $D/pg.log -w start >/dev/null
$PGBIN/createdb -h $D -p 55432 -U postgres verify
(cd sorting_service && exec /tmp/acc-venv/bin/python transaction.py) >$D/py.log 2>&1 & PY=$!
DB_USER=postgres DB_PASSWORD=unused DB_NAME=verify DB_HOST=127.0.0.1 DB_PORT=55432 PORT=8001 \
  node server.js >$D/node.log 2>&1 & NODE=$!
sleep 6; B=http://127.0.0.1:8001/api; J='Content-Type: application/json'
c(){ curl -s -w ' [%{http_code}]\n' "$@"; }
c -X POST $B/user/register -H "$J" -d '{"username":"verify","password":"verify-local"}'
c -X POST $B/user/login -H "$J" -d '{"username":"verify","password":"verify-local"}'
c -X POST $B/client/create -H "$J" -d '{"clientName":"Verify Client","userId":1}'
curl -s -o $D/up.json -w 'upload [%{http_code}]\n' $B/bank-record/upload -F clientId=1 -F csvFile=@sorting_service/testing.csv
curl -s -o $D/pred.json -w 'predict [%{http_code}]\n' -X POST $B/bank-record/predict -H "$J" -d '{"bankRecordId":1}'
node -e 'const r=require(process.argv[1]),p=require(process.argv[2]);console.log("uploaded",r.length,"classified",p.predictedCsvData.length)' $D/up.json $D/pred.json
curl -s -o $D/export.iif -w 'export [%{http_code}]\n' -X POST $B/bank-record/export-iif -H "$J" -d '{"bankRecordId":1}'
grep -c '^TRNS' $D/export.iif
kill $PY $NODE; $PGBIN/pg_ctl -D $D/data -w stop >/dev/null; rm -rf $D uploads
```

Pass: register 201, the other calls 200, and the `TRNS` count equals the classified count. Do not paste transaction rows into logs or PRs.

## Model only

```bash
(cd sorting_service && /tmp/acc-venv/bin/python svm_model_testing.py | grep -E 'Accuracy|Total')
```

Compare the accuracy with `main`. `svm_model_training.py` overwrites the committed model; run it only when retraining is the task.
