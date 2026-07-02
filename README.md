# Beydhabo Security — Nidaamka Amniga

Nidaamka la-socodka amniga magaalada **Beydhabo** ee Wasaaradda Amniga (KGS). Waxaa lagu dhisay **Next.js**, **React**, **Tailwind CSS**, iyo **Firebase Firestore**.

## Waxa uu qabto

- **Dashboard** — tirooyinka kamaradaha, gawaarida ciidanka iyo shacabka + shaqooyinka socda
- **Kamaradaha CCTV** — diiwaangelinta IP address-yada (ma jiraan khariidadaha xaafadaha)
- **Gawaarida Ciidanka** — bog diiwaangelin
- **Gawaarida Shacabka** — diiwaangashan / aan diiwaangashanayn (KGS)

## Bilow degdeg ah

### 1. Rakib dependencies

```bash
npm install
```

### 2. Firebase

1. Abuur mashruuc cusub [Firebase Console](https://console.firebase.google.com)
2. Ku dar **Firestore Database** (test mode ama rules adag)
3. Nuqul `.env.example` → `.env.local` oo buuxi qiimayaasha config-ka

### 3. Firestore Collections (automatic)

App-ku wuxuu isticmaalaa:

| Collection | Ujeeddo |
|------------|---------|
| `cameras` | Kamaradaha CCTV |
| `military_vehicles` | Gawaarida ciidanka |
| `public_vehicles` | Gawaarida shacabka |
| `activities` | Log dashboard |

### 4. Firestore Rules (tusaale development)

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      allow read, write: if true; // PRODUCTION: isticmaal auth + rules adag
    }
  }
}
```

### 5. Orod app-ka

```bash
npm run dev
```

Fur [http://localhost:3000](http://localhost:3000)

## Qaab dhismeedka

```
src/
├── app/
│   ├── page.tsx              # Dashboard
│   ├── cameras/
│   ├── military-vehicles/
│   └── public-vehicles/
├── components/
├── lib/
│   ├── firebase.ts
│   └── firestore.ts
└── types/
```

## Fiiro gaar ah

- **Ma jiraan khariidad** — xaafadaha waxaa lagu muujiyaa liis qoraal ah oo keliya
- Kamaradaha: badhanka **Fur** wuxuu furaa `http://IP:PORT` — hubi in network-kaagu u oggol yahay
- Production: ku dar Firebase Authentication iyo Firestore rules ammaan ah

## License

Mashruuc gaar ah — Wasaaradda Amniga Beydhabo / KGS

waxaa sameeyey Eng maslah mohamuud haaji Ali 
tell 252617179076
