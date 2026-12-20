# Як підняти стенд і зібрати докази 


## 1. Витягти образ цілі 
```powershell
docker pull bkimminich/juice-shop:v20.5.0
```

## 2. Ізольована мережа 
```powershell
docker network create --driver bridge --internal jsnet
```

## 3. Ціль
```powershell
docker run -d --name juiceshop --network jsnet bkimminich/juice-shop:v20.5.0
```

## 4. Атакувальний контейнер 
```powershell
cd C:\Users\lex\WebstormProjects\rgr-juiceshop-v13\stand
docker build -t js-attacker -f Dockerfile.attacker .
```

## 5. Атаки + збір доказів 
```powershell
docker run --rm --network jsnet -v "C:\Users\lex\WebstormProjects\rgr-juiceshop-v13:/work" js-attacker bash /work/stand/run_all.sh
```

## 6. Перевірка ізоляції
```powershell
docker run --rm --network jsnet js-attacker bash -lc "curl -s http://juiceshop:3000/rest/admin/application-version; echo; curl -sS --max-time 5 https://example.com; echo exit=$?"
```
