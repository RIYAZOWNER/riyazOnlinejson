# GOOD App Auto-Update (JSON + APK)

Update popup sirf tab dikhta hai jab installed version `currentVersion` se
chhota ho. Login screen par koi update layout ya button nahi hai - check login
screen se trigger hota hai, lekin poora update UI aur workflow
`UpdateManager` (update system) ke andar rehta hai.

Code: `app/src/main/java/com/pubgm/utils/UpdateManager.java`

---

## 1. update.json format

Project root me ready file hai: `update.json`

```json
{
  "currentVersion": "1.1",
  "oldVersion": "1.0",
  "apkUrl": "https://github.com/Jagdishvip/ONLINELOADER/releases/download/1.1/GODL-update-release.apk"
}
```

| Field | Zaroori? | Matlab |
|---|---|---|
| `currentVersion` | Haan | Latest published version. Installed isse chhota ho to update aayega. |
| `oldVersion` | Haan | Previous published version. Hamesha `currentVersion` se chhota rakho. |
| `apkUrl` | Haan | Seedha APK download link. File name isi URL se automatic liya jata hai. |

- APK ka naam manually kahin nahi dena hai - URL ke last part se as-it-is use
  hota hai (example: `GODL-update-release.apk`).
- User-Agent manually set karne ki zaroorat nahi hai.
- `update.json` reachable na ho ya `currentVersion` / `apkUrl` missing ho to
  koi popup nahi aata (silent skip), app normal chalti rehti hai.

## 2. Version detection rule

```
installed < currentVersion  -> update available
installed >= currentVersion -> up to date (popup nahi)
oldVersion >= currentVersion -> config invalid, popup nahi
```

## 3. Naya update publish karne ke steps

1. `build.gradle` me version badhao:
   ```gradle
   versionName = '1.1'
   versionCode = 2
   ```
2. Release APK build karo.
3. GitHub par **release** banao aur APK asset upload karo.
4. Repo ki `main` branch me `update.json` update karo:
   - `currentVersion` = naya version
   - `oldVersion` = purana version
   - `apkUrl` = naye APK ka direct link
5. Purani app kholne par login screen ke upar popup aayega:
   **New Update Available -> Download Update -> progress % -> Install Update**.

## 4. Zaroori rules

- APK ka package name `com.godl.abhi` hona chahiye, warna download reject.
- Download app-specific folder (`.../updates/`) me hota hai, storage
  permission ki zaroorat nahi.
- Download ke baad size + package verify hota hai, phir install prompt.
- Unknown apps permission na ho to app khud settings kholti hai; wapas aate
  hi install prompt aa jata hai.
- JSON URL me `?t=<timestamp>` add hota hai, isliye CDN cache purana popup
  nahi dikhata.
