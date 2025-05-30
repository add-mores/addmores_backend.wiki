### BACKEND STREAMLIT(0.1v)
```bash
$ cd backend
$ mv temp/main.py .
$ source .venv/bin/activate
$ streamlit run main.py
```

### BACKEND FASTAPI(0.3v)
```bash
$ cd backend/app
$ source .venv/bin/activate
$ uvicorn app.main:app

-Ops
$ sudo /home/ubuntu/backend/.venv/bin/uvicorn app.main:app --host 0.0.0.0 --port 443   --ssl-keyfile /etc/letsencrypt/live/api.addmore.kr/privkey.pem   --ssl-certfile /etc/letsencrypt/live/api.addmore.kr/fullchain.pem
```

### FRONTEND (0.3v)
```bash
$ cd frontend/my-app
$ pnpm dev

-Ops
$ pnpm build
$ pnpm start
```