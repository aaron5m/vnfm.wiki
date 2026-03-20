**requirements: docker**

---

These instructions are just to see the example onboarding suite on your local machine and begin developing.

---

1. Clone the repo and cd in
```
git clone https://github.com/aaron5m/vnfm
cd vnfm
```

2. Start it up with docker and apply alembic migrations
```
docker compose up -d --build
docker compose exec fastapi alembic upgrade head
```

3. Check it out at `http://localhost`