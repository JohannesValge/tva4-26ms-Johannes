# K-TVA4-26MS – Johannes Valge

Minu repo kursusel "Rakendusserverid". Kaustas `public/` olev leht läheb iga `main`-i merge'i järel automaatselt kursuseserverisse ja GitHub Pagesi.

## Lingid

- Minu leht kursuseserveris: http://johannes.193.40.160.3.sslip.io
- Kohvik Kase leht: http://johannes.193.40.160.3.sslip.io/demo/
- GitHub Pages: https://johannesvalge.github.io/tva4-26ms-Johannes/

## Veebiserver ja rakendusserver

**Veebiserver** (nt Nginx) võtab vastu HTTP päringu ja saadab tagasi valmis faili: HTML, CSS või pildi. Ta ei käivita minu koodi. Minu praegune leht on staatiline, nii et seda serveerib ainult Nginx.

**Rakendusserver** (nt Node.js, Gunicorn, Kestrel) käivitab rakenduse koodi ja arvutab vastuse iga päringu jaoks eraldi, näiteks loeb andmebaasist andmeid ja tagastab need JSON-ina. Tavaliselt on veebiserver selle ees: Nginx tegeleb HTTPS-i ja failidega ning saadab `/api/...` päringud rakendusserverile edasi.

## 404 ja 502

- **404 Not Found:** server töötab, aga küsitud faili või aadressi pole olemas. Näiteks vale tee või fail on vales kaustas.
- **502 Bad Gateway:** Nginx töötab, aga ei saa vastust rakendusserverilt, kellele ta päringu edasi saatis. Tavaliselt on rakendus maas või kuulab vales pordis.

Lühidalt: 404 puhul on viga aadressis, 502 puhul on viga Nginxi taga olevas rakenduses.

## Deploy teekond

```mermaid
flowchart LR
    A[Minu arvuti] -->|git push| B[Haru GitHubis]
    B --> C[Pull Request]
    C --> D{CI: html-kontroll}
    D -->|punane| B
    D -->|roheline| E[Merge main-i]
    E --> F[Deploy: rsync üle SSH]
    E --> G[GitHub Pages]
    F --> H[Kursuseserver /var/www/johannes]
    H --> I[Nginx]
    I --> J[Brauser]
```

`main` on kaitstud: sinna saab muudatusi tuua ainult Pull Requestiga ja ainult siis, kui CI on roheline. Deploy kasutab eraldi deploy-võtit, mis on GitHubis Secretsis.
