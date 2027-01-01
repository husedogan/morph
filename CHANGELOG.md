# Sürüm Geçmişi

## [1.4.45]

- **Düşük Öncelikli İyileştirmeler (`Y-01`, `Y-07`):** `MorphEnginesPlugin.java` `fetchTextHttpWithFinalUrl` içindeki `tokenRefresh` bloğunda çerez kapalıyken (`NO_COOKIE_SENTINEL`) 401/403 anında atılan gereksiz 1 ek retry kaldırıldı; `morphEnginesBridge.ts` Cobalt ses modunda `160`/`192` kbps seçimleri `128` yerine `256` kbps olarak yukarı yuvarlanıyor (kalite kaybı önlendi).

## [1.4.43]

- **Çerez Koruması & İndirici (`Y-01`, `Y-02`, `Y-06`, `Y-07`):** `LinkDownloader.tsx` içinde manuel çerez kasası boşken `bypassCookies:'1'` basılması düzeltildi (`cookieExplicitlyDisabled` ayrıldı) ve `retryFailedLink` `showSubtitlesAndCookie` bağımlılığından kurtarıldı; `MorphEnginesPlugin.java` içindeki 6 `tokenRefresh` bloğu `NO_COOKIE_SENTINEL` korumasına alındı ve `downloadDashToMp4` `extraHeaders` sonrası sentinel yeniden kilitlendi; DASH ayrıştırıcısı `AdaptationSet` yüksekliği ve rep-level `audio/mp4` MIME ayrımını destekliyor; Cobalt ses modunda `videoQuality` yerine `audioBitrate` gönderiliyor.
- **Canlı Yakalama Tarayıcısı (`Y-03`):** `server.ts` `/api/idm-proxy` içinde opaque sandbox (`origin === 'null'`) `postMessage` hatası düzeltildi.
- **Video & Galeri (`Y-04`, `Y-05`):** `ffmpegOps.ts` içindeki 8 `buildH264VideoEncodeArgs` çağrısının tamamı gerçek `Math.max(outW, outH)` geçiriyor (`orig` 1440p/4K doğru H.264 seviyesi); `remuxTsToMp4` (fMP4 HLS dahil) `KEY_ROTATION` → `setOrientationHint` uyguluyor.
- **Güvenlik, RAM & UI (`Y-08`, `Y-09`, `Y-10`, `Y-11`, `Y-12`):** `docxToMarkdown`, `docOfficeExtras.ts` ve `projectStorage.ts` `readZipEntryCapped` ile korundu; `localBeamTransfer.ts` dosya adı sanitizasyonu (`..`/`.`/Windows reserved), `meta.size` doğrulaması ve `meta=null` sıfırlaması eklendi; `githubUpdater.ts` `isValidApkBlob` hatasında doğrulamasız `a.click()` yerine `{ok:false}` + `error` bildiriyor; `AdminPanel.tsx` hata çubuğu aralığı `gap-1` olarak sıkıştırıldı (buton boyutlarına dokunulmadı); `tests/v1443-audit-fixes.test.mjs` eklendi.

## [1.4.41]

- **Video & Ses Akıcılık (`ffmpegOps.ts`, `EditorPopups.tsx`):** `buildH264VideoEncodeArgs` içine `1440p` (`5.0`/`5.1`) ve `4K` (`5.1`/`5.2`) dinamik H.264 seviyesi eklendi; `[aout]` ses zincirine (ters çevirme hariç) `aresample=async=1:first_pts=0` eklendi; `ExportConfirmPopup` `checkExportMemoryRisk` çağrısına gerçek `sourceSizeBytes` geçirildi.
- **İndirici Çerez, DASH & Yedek Motor Şeffaflığı:** `downloadUrlToDisk`, `downloadDashToMp4` ve `downloadMuxedStreamsToMp4` TS+Java köprülerine `disableWebViewCookie` / `NO_COOKIE_SENTINEL` eklendi; `downloadDashToMp4` artık `maxHeight` ile istenen çözünürlük üst sınırını uyguluyor; `yt-dlp` `403` fallback sırasında eşlikçi `pairReq` isteği `usedAltClient` ile alternatif `player_client` zincirini devralıyor; NewPipe → `yt-dlp` yönlendirmesinde açık bilgilendirme gösteriliyor.
- **RAM & Güvenlik Sertleştirme:** `officeOps.ts` ZIP-bomb koruması için `readZipEntryCapped` (24 MB XML sınırı) ve XLSX satır/sütun sınırı (`20000×256` seyrek `Map`) eklendi; `localBeamTransfer.ts` içine `512 MB` boyut tavanı, `meta.name` sanitizasyonu, çift kopya kaldırma ve `close`/`error` dinlemesi eklendi; `githubUpdater.ts` stream SHA-256 uyuşmazlığında doğrulamasız fallback yerine `{ok: false}` dönüyor. *(Buton boyutları, pinch-zoom ve PDF kelime düzenlemeye dokunulmadı.)*

## [1.4.39]

- **FFmpeg `-af` / `-filter_complex` Çakışma Düzeltmesi:** `single_main_encode` yolunda `-filter_complex` zaten `[aout]` üretirken ayrıca üst seviye `-af aresample=async=1:first_pts=0` eklenmesi engellendi (FFmpeg çıkış hatası giderildi).
- **Dinamik H.264 Seviyesi (`-level`):** `buildH264VideoEncodeArgs` çözünürlük ve FPS'ye göre dinamik seviye (`4K60` → `5.2`, `4K30` → `5.1`, `1080p60` → `4.2`, diğerleri → `4.1`) seçiyor.
- **Bağımsız Hız Dönüşümü `PTS` Düzeltmesi:** `video_speed` tekil dönüşümünde `setpts=(PTS-STARTPTS)*...` ile başlangıç zaman damgası sıfırlanıyor.
- **WASM Bellek Koruması (`inputSizeBytes`):** `EditorPopups.tsx`, `MediaConvertersDrawer.tsx` ve `VideoExtrasDrawer.tsx` artık `checkExportMemoryRisk` çağrısına gerçek tahmini/dosya boyutunu (`inputSizeBytes`) geçiriyor.
- **Eski Android Galeri Tarama Desteği:** `MorphEnginesPlugin.java` eski `FileOutputStream` fallback yollarına (`saveFileToMediaStore`, `publishCachedFileToMediaStore`) `MediaScannerConnection.scanFile` eklendi.

## [1.4.37]

- **Faz 1 — Video Akıcılığı, GOP & Ses Senkronu:** `buildH264VideoEncodeArgs` içine `-profile:v high -level 4.1`, düzenli GOP (`-g ${effFps*2} -keyint_min ${effFps}`) ve VFR→CFR (`-fps_mode cfr`) eklendi; hız dönüşümünde `setpts=(PTS-STARTPTS)*...` ile `start_time` kayması giderildi; `single_main_encode` ses çıkışına `-ar 48000 -ac 2 -af aresample=async=1:first_pts=0` eklendi.
- **Faz 2 — MediaCodec, Yön (Rotate) & Galeri Bütünlüğü:** `h264_mediacodec` yoluna `-maxrate`/`-bufsize` eklendi (fallback'te kullanıcı bitrate'i korunur); `MediaMuxer` video birleştirme/kesmede `setOrientationHint(rotation)` ile dikey videoların yan dönmesi önlendi; `publishFileToMediaStoreDownloads` içine yazılan bayt sayısı (`copiedBytes == srcFile.length()`) ve `IS_PENDING` güncelleme doğrulaması eklendi.
- **Faz 3 — `300px` Export UI & Büyük WASM Koruması:** `300px` ekranlarda format butonları (`grid-cols-3 min-[380px]:grid-cols-5 min-h-[38px]`), kodlayıcı profili (`grid-cols-1 min-[340px]:grid-cols-3`), çözünürlük etiketleri (`480p/1440p` `360px` altında gizli) ve `ExportConfirmPopup` alt butonları (`flex-col-reverse min-[340px]:flex-row`) rahatlatıldı; `deviceGuard.ts` içine `>100 MB` WASM bellek uyarısı eklendi.

## [1.4.35]

- **`NewPipeExtractor v0.27.3` + `OkHttp 4.12.0`:** `NewPipeExtractor` en güncel `v0.27.3` sürümüne yükseltildi; `OkHttp 5.5.1` Android `compileSdk 37` istediği için Capacitor API 36 uyumlu en kararlı `4.12.0` sürümüne sabitlendi.
- **Otomatik Çakışma Algılama & Güvenli Geri Dönüş (Log'a Yansır):** `MorphHttpDownloader` artık `OkHttpClient`'ı tembel (`lazy`) ve `Throwable`/`LinkageError` korumalı başlatıyor; herhangi bir sürüm/ABI çakışması olursa çökmek yerine otomatik `HttpURLConnection`'a düşüp `ENGINE_CONFLICT` kaydını doğrudan **`logs` paneline** (`adminErrorLog`) yazıyor. `getEnginesStatus()` ve `initNewPipe()` da tüm sınıf/bağlantı hatalarını yakalayıp raporluyor.

## [1.4.33]

- **`OkHttp 4.12.0` (Apache-2.0) Yükseltmesi:** `MorphHttpDownloader` ham `HttpURLConnection`'dan `OkHttpClient`'a geçirildi (HTTP/2, bağlantı havuzu, otomatik gzip, http↔https yönlendirme, bağlantı/okuma/çağrı zaman aşımı `12/18/24 sn`, geçici ağ hatasında otomatik tekrar).
- **`yt-dlp` 403 Alternatif İstemci Zinciri:** YouTube `poToken` yokken `403` / `bot` hatası alınırsa tek sefer `android_vr,tv,web_safari` alternatif istemci zinciriyle yeniden deneniyor.
- **HLS & DASH Kalite Seçimi:** `downloadHlsToMp4` ve `downloadDashToMp4` artık `maxHeight` parametresine göre istenen çözünürlüğü (`<= maxHeight`) seçiyor; her zaman en yüksek bant genişliğine kilitlenmiyor.
- **Çekmece Bildirimleri & Kuyruk Varsayılanı:** `DownloaderExtrasDrawer` içine `onToast` verilmediğinde görünen dahili bildirim şeridi eklendi; `toggleQueueItemMode` varsayılan video kalitesi `'720p'` → `'best'` olarak eşitlendi.

## [1.4.31]

- **NewPipe `v0.27.2` & Gerçek Hata Sebebi:** `NewPipeExtractor` `v0.27.1` → `v0.27.2` güncellendi; YouTube/SoundCloud/Bandcamp/media.ccc.de dışındaki sitelerde artık önce NewPipe denenip *"yanıt vermedi"* uyarısı verilmiyor; yedek motora geçiş banner'ı artık genel *"yanıt vermedi"* yerine gerçek kısa nedeni (`HTTP 403`, `HTTP 429`, `zaman aşımı`, `desteklenmiyor`) gösteriyor.
- **İndirme & Kesit Kalite Doğruluğu:** NewPipe orta kesit WebM→MP4 Tier 2/3 yolunda `useWebmMux` yerine `effectiveWebmMux` kullanılıyor (`.mp4` içine WebM baytı yazılması engellendi); `yt-dlp` `≤720p` artık 360p muxed yerine `bestvideo[height<=h]` öncelikli seçiyor; `yt-dlp` `pairReq` eşlikçi isteğinden sabit `player_client` kaldırılıp `[height<=h]` ve `parseSafeExtraHeaders` eklendi; Cobalt ses formatı seçili kaliteye göre (`mp3`/`m4a`/`opus`/`ogg`) ayarlanıyor.
- **Eklenti, Kuyruk & İptal Dayanıklılığı:** Native Cobalt `CapacitorHttp.post` `AbortSignal` iptaline uyuyor; `DownloaderExtrasDrawer` devam doğrulamasında `part.referer` gönderiliyor; `downloadQueueStore` `postPipeline` hatasını sessizce yutmak yerine tamamlanan kartta sarı uyarı olarak gösteriyor.

## [1.4.29]

- **MediaStore Dosya Adı Regresyon Düzeltmesi:** `publishFileToMediaStoreDownloads` içine `displayName` parametresi eklendi; `saveFileToMediaStore` ve `publishCachedFileToMediaStore` artık geçici `ms_*` / `ms-stage-*` isimleri yerine gerçek temiz dosya adını (`safeName`) kaydediyor.
- **Sade İndirici Çerez Regresyon Düzeltmesi:** `LinkDownloader.tsx` içinde `opts.bypassCookies = '1'` yalnızca kullanıcı çerezi açıkça kapattığında (`!cookieEnabled`) gönderiliyor; sade modda (`simpleMode`) kayıtlı çerez/WebView oturumları artık ezilmiyor.
- **Kitaplık 65+ Lazy Önizleme:** `LibraryItemThumb` artık `previewUrl` boş kalan 65. ve eski görseller için görünür olunca (`IntersectionObserver`) `item.blob` üzerinden güvenli lazy önizleme üretiyor (çıkışta otomatik `revokeObjectURL`).
- **WebView Pinch-Zoom Kilidi:** `index.html` viewport meta etiketine `maximum-scale=1.0, user-scalable=no` geri getirildi (uygulama içi stüdyo dokunmatik/sürükleme kararlılığı korunur; büyütme `uiScale` ile sürer).
- **OTA Yönlendirme & Ağ/RAM Dengesi:** GitHub APK yönlendirme kontrolü HTTPS zorunlu kalarak `github.com` ve `*.githubusercontent.com` olarak esnetildi; `MorphHttpDownloader` bağlantı/okuma zaman aşımı 12/18 sn'ye sıkılaştırıldı; 4 GB cihaz WASM tavanı 120→150 MB olarak dengelendi.

## [1.4.27]

- **Android Storage, Kitaplık LRU & APK Koruması (`A-01R`, `A-03R`, `A-04R`, `A-07R`):** `saveFileToMediaStore` fallback çift dosya adı ve paralel `tmpFile` yarışı giderildi; >4 MB dosyalar `Directory.Cache` + `publishCachedFileToMediaStore` üzerinden parçalı yayınlanarak ~140 MB Base64 RAM sıçraması kaldırıldı; kitaplık `loadLibraryItems` >64 görselde üstteki en yeni önizlemeleri iptal etmeyecek şekilde MRU + ilk 64 korumalı yapıldı; `reconcileLibraryWithDisk` yeni disk kayıtlarında `f.relPath` koruyor; APK yönlendirme host doğrulaması `new URL().getHost()` ve tam GitHub izin listesine daraltıldı.
- **İndirici, Çerez, NewPipe & Kesit (`D-01R`–`D-04R`, `F-03R`):** Çerez kapalıyken (`cookieEnabled=false`) `bypassCookies` ve Java `NO_COOKIE_SENTINEL` ile tüm native HTTP/HLS/Muxed yollarında WebView çerez sızıntısı kesildi; global `NewPipe` seçimi yeni URL yapıştırıldığında artık ezilmiyor; NewPipe 1440p/4K WebM orta kesitlerde kare-doğru MP4 `libx264+aac` kodlaması ve 25 sn `StreamInfo.getInfo` zaman aşımı eklendi; kesit girişi `.slice(0, 12)` ile `maxLength=12` eşitlendi ve kuyruk tekil sekme `sponsorBlock/subtitles` bayraklarından izole edildi; Native `CapacitorHttp` boyut sondasına `2xx && !text/html` koruması eklendi.
- **Video/Ses & FFmpeg (`E-01R`, `E-08R`, `E-12R`):** `ffmpegOps.ts` içinde 57 animasyon/pan `color=c=black` girdisine `:r=${effFps}` eklenerek 25 fps kırpılması giderildi; `audioStudioOps.ts` ve `runWasmFallback` dinamik mobil RAM kapısına bağlandı; `AudioStudio.tsx` `visibilitychange` arka plan durdurma eklendi; `VideoEditor.tsx` klip bölmede `detachedFromVideoClipId` yeniden eşlendi.
- **Güvenlik, Arşiv, Redaksiyon & Açılış Hızı (`G-01R`, `G-08R`, `G-11R`, `P-01R`, `P-02R`, `P-03R`, `F-01R`, `F-04R`, `N-04R`):** `getMergedCookieForUrl` referer HTTPS `Secure` çerezinin düz HTTP'ye sızması kapatıldı; `/api/download-stream` güvenli `decodeURIComponent` + RFC 5987 `filename*` kullanıyor; Arşiv Gezgini streaming `readZipEntryCapped` + `isSafeZipEntryPath` ile ZIP-bomb/Zip-Slip korumasına alındı; redaksiyonda düzleştirme kapalıyken sahte siyah kutu yerine `burnRedactionsSafely` vektör redaksiyonu ve `getCropBox()` boyutu kullanılıyor; `Diğer` PIN kutusu her zaman `type="password"`; `normalizeSearchTr` son 2 arama ekranına bağlandı; `safe-package-coverage.test.mjs` `pdfExtras` regex'i düzeltildi; `vite.config.ts` ağır PDF/ZIP/Studio chunk preload'larını açılıştan çıkardı. *(PDF kelime düzenlemeye 0 mantık dokunuşu.)*

## [1.4.25]

- **Dalga 4 — Bellek, Soket & Sözleşme Dayanıklılığı (`E-12`, `A-08`, `A-09`, `F-05`/`O-11`):** `ffmpegOps.ts` içinde 4–6 GB Android cihazlar için dinamik WASM girdi tavanı (`120/180 MB`); `MorphHttpDownloader` `try / finally { conn.disconnect(); }` ile soket sızıntısı kapatıldı; `downloadMuxedStreamsToMp4` `integrityGuard` doğrulamasını çalıştırıyor ve `autoSubFolder` varsayılanı diğer 5 motorla (`false`) eşitlendi; `SettingsScreen` proje temizleme aksiyonu `useAsyncActionLock` ile çift dokunma yarışına karşı korundu. *(PDF kelime düzenlemeye 0 dokunuş.)*

## [1.4.23]

- **Dalga 3 — 9 `Pro` Dosya Adı Temizliği (`F-01`):** Tüm aktif `Pro` ekli dosya adları temizlendi (`AudioStudio`, `ImageStudioModal`, `LinkDownloader`, `PdfAndArchiveModal`, `SettingsToolsTab`, `audioStudioOps`, `imageStudioOps`, `pdfExtras`, `workspaceStore`) ve 45 kaynak/test dosyası eşzamanlı güncellendi. *(PDF kelime düzenleme mantığına 0 dokunuş — sadece `pdfProExtras`→`pdfExtras` import yolu.)*
- **Dalga 3 — Repo Hijyeni (`F-06`):** Tekrarlı kilit dosyası `bun.lock` ve eski `.morph-baseline/` + `.morph-telemetry-baseline/` kalıntıları kaldırıldı (tamamı git geçmişinde saklı).
- **Dalga 3 — Tutarlılık (`N-06`, `O-09`):** `MorphTerminalModal` tekerlek simge önceliği `wheelIconStyle || expWheelShape` ile eşitlendi; `DocumentViewerModal` altyazı araması Türkçe `normalizeSearchTr` kullanıyor.

## [1.4.21]

- **Dalga 2 — İndirici, Kesit & Kuyruk (`D-05`, `D-06`, `D-07`):** `parseTrimTimeToSec` sıkı doğrulama (`01:30:` / `01:90` reddi, `1.50` belirsizliği giderildi, `maxLength=12`); `NewPipe` pinlendiğinde eski `yt-dlp` parıltısı gizlendi; `yt-dlp` zaman aşımı ve tekrar sayısı mobilde hızlandırıldı (`--socket-timeout 15 --retries 4 --fragment-retries 5`); tekil sekme `trimStart/trimEnd` değerlerinin kuyruk öğelerine sızması kesildi; HLS ayrı ses izi başarısız olduğunda sessiz MP4 üretimi engellendi.
- **Dalga 2 — Android, APK Doğrulama & IDB (`A-03`, `A-04`, `A-07`):** APK yönlendirme zincirinde her adımda HTTPS + GitHub host doğrulaması ve `checksums.sha256` yedek doğrulaması; `openDownloadedFile` chooser `ClipData` + okuma izni ve `Uri.fromFile` kaldırma; `libraryDb` 64'lü Blob URL LRU + `relPath` koruması + `onversionchange` temiz kapatma.
- **Dalga 2 — Türkçe Arama, Gizlilik & UX (`F-03`, `F-04`/`O-09`, `F-05`/`O-11`, `G-09`, `G-10`, `N-02`, `O-12`):** Paylaşılan `normalizeSearchTr` 4 arama ekranına bağlandı (`İ/ı` aramaları); `index.html` pinch-zoom açıldı; `linkMetadata` `HEAD/GET` `res.ok` + HTML reddi; `cancelServerJob` boolean dönüşü; `WebIdmBrowserModal` Tümünü Aktar geçici gizlilik temizliği; `prefsBackup` `dlProxyUrl` sızıntısı kapatıldı; `Diğer` rozet sayacı **23/23** eşitlendi; `useAsyncActionLock` çift-dokunma hook'u eklendi. *(PDF kelime düzenleme dosyalarına 0 dokunuş.)*

## [1.4.19]

- **Dalga 1 — `MediaStore.Downloads` (`A-01`):** Android 10+ üzerinde `saveFileToMediaStore` köprüsü eklendi; `saveOrDownloadBlob` artık dosyaları atomik (`IS_PENDING 1→0`) biçimde doğrudan görünür `İndirilenler/Morph/` klasörüne yayınlıyor.
- **Dalga 1 — CI Sürüm & Lockfile Kilidi (`A-02`, `F-02`):** `build-apk.yml` tek-sayılı sürümleri (`1.4.19`, `1.4.21`…) otomatik **Beta (`prerelease: true`)** olarak etiketliyor ve `cache: 'npm'` kullanıyor; `check-version.mjs` artık `package-lock.json` sürüm uyumunu doğruluyor.
- **Dalga 1 — Çerez, 403 & Kesit Onarımları (`D-01`–`D-04`):** `cookieEnabled` `localStorage`'da kalıcı; `16.3` tek tıkta gerçekten çerezsiz yeniden deniyor (`bypassCookies`); Java `disableWebViewCookie` ile WebView çerez geri-enjeksiyonu kesildi; `yt-dlp` sabit `player_client` kilidi yalnızca `poToken` varken aktif ve `--download-sections` artık `--force-keyframes-at-cuts` ekliyor; NewPipe açık uçlu kesit & uzak ses kesiti (`aac`/`libopus`) ve FFmpeg `stderr` günlüğü eklendi.
- **Dalga 1 — Güvenlik & Video 60fps (`G-01`, `G-02`, `G-07`, `G-08`, `E-01`):** `/api/download-stream` XML/XSL/MathML engelleyip `attachment` + `CSP sandbox` zorluyor; `WebIdmBrowserModal` `postMessage` origin filtresi; `redactAdminErrorText` SOCKS5/`?st=`/PO Token/CLI maskeleme ve `DiagnosticSession.step()` redaksiyonu; HTTPS `Secure` çerezlerin düz HTTP'ye sızması kapatıldı; `ffmpegOps.ts` 5 `color=c=black` katmanına `:r=${effFps}` eklenerek 60fps→25fps judder giderildi. *(PDF kelime düzenleme dosyalarına 0 dokunuş.)*

## [1.4.17]

- **Çerez `Açık/Kapalı` & `Temizle`:** İndirici çerez kutusuna bağımsız `Açık/Kapalı` anahtarı ve `Temizle` butonu eklendi; kapalıyken çerez gönderilmez ve `yt-dlp` **Önerilen** olarak takılı kalmaz.
- **`NewPipe` motor sırası:** `dlForceH264`, çerez veya `Bölümler/ID3` ayarları artık kullanıcının açıkça seçtiği `NewPipe` motorunu `yt-dlp` ile ezmiyor.
- **`Kesit Seç` süre girişi:** Etiket kırpılması giderildi, `→ HH:MM:SS` önizlemesi alta alındı, odaklanınca tüm metin seçiliyor ve yazarken kırmızı hata uyarısı yanıp sönmüyor.
- **Yenilenen `QuickLogsPanel`:** `Tümü / Hata / Uyarı` filtre sekmeleri, `TXT / JSON` dışa aktarma, onaylı `Temizle`, tek tek açılır kartlar, per-kayıt kopyala/ayrı indir ve depolama hata `try/catch` + klasör yolu toast'ı eklendi.

## [1.4.15]

- **Kesit (trim) donma & ses kayması düzeltmesi:** `MorphEnginesPlugin.java` içinde hem çift akışlı (adaptive) hem tek akışlı (muxed) ortadan kesitlerde `-c copy` yerine kare-hassas **`libx264 (veryfast, crf 21) + aac (128k)`** kodlama kullanılıyor; 5.48 sn sessiz başlangıç, kırpılma ve GOP donmaları giderildi.
- **`NewPipe` motor sırası düzeltmesi:** `linkDownloader.ts` içinde kayıtlı çerez (`hasManualCookie`) artık kullanıcının açıkça seçtiği `NewPipe` motorunu ezip `yt-dlp`'yi başa almıyor.
- **`Diğer` şifre kutusuna `logs` kısayolu:** Kilitli `Diğer` şifre kutusuna **`logs`** yazınca `QuickLogsPanel` lazy-load açılır; **Kopyala** ve **Cihaza Kaydet (`.txt`)** ile hızlı log paylaşımı sağlanır (`SettingsScreen` doğrudan `adminErrorLog` import etmez).

## [1.4.13]

- **Kenar görünümü geri alma:** Yatay kaydırma soldurma sınıfı (`.morph-scroll-fade-x`) 14 bileşenden kaldırıldı; sol/sağ kenar çizgileri artık silinmeden net görünüyor (yalnızca orijinal `StudioBottomBar` korundu).
- **Kesit (trim) hız geri alma:** `MorphEnginesPlugin.java` içinde uzun YouTube videolarında tüm dosyayı indirmeye zorlayıp takılmaya yol açan `canRemoteDualTrim` sınırı geri alındı.
- **`Ayarlar → Deneysel → Diğer` — `16 · Çerez Çözüm Yolları`:** 3 bağımsız, varsayılan kapalı seçenek eklendi: `403’te Otomatik Çerezsiz Yeniden Dene`, `Tek Dokunuşla Tarayıcıdan Çerez Al`, `Hata Kartında Çerez Temizle Butonu`.
- **`Diğer` sıralama & sayaç düzeltmesi:** Atlama/karışıklık olan slot numaraları baştan sona **`1–23`** sıralandı ve üst rozet sayacı tüm 22 switch'i doğru sayacak şekilde güncellendi.

## [1.4.11]

- **Veri kaybı & yarış koruması:** IDB kota doluluğunda sahte "Proje kaydedildi" ve taslak silinmesi önlendi; kuyrukta çift başlatma ve iptal sonrası `done` işaretleme yarışları kapatıldı; silinen video sonrası yetim ayrılmış ses düzeltildi.
- **Video Düzenleyici & Ses/FFmpeg:** Klip maskesi önizleme/export 100× farkı düzeltildi; gecikmeli harici seste fade zarfı `adelay` öncesine alındı; ses ayırma senkronu ve ortalanmış yumuşak kadraj kırpma eklendi; Ses → MP4 boyut optimizasyonu (`15 fps / veryfast / -crf 30 / -maxrate 350k`); arka planda rAF/ChromaKey durdurma; ID3 düşük bellek; slayt/altyazı/boyut tahmini düzeltmeleri.
- **Bağlantı İndirici, Kesit & WebIDM:** Android kesit önceliği **`ytdlp_native → newpipe → builtin`**; NewPipe çift akışlı uzak kesit ses kayması ve `audioOnly` trim düzeltmesi; `Mb/s` vs `MB/s` 8× hız hatası; HLS `BYTERANGE`/`EXT-X-MAP` ve sessiz video uyarısı; Scoped Storage `MediaStore.Downloads` + yetim `IS_PENDING=1` temizliği.
- **PDF, Belge & Arşiv:** Çok fontlu satır kayma/çiftlenme ve Undo/Redo seçim kutusu düzeltmesi; kayıt sonrası **Kaydedilen PDF Önizlemesi**; çoklu Form XObject klon & COW redaksiyon; OCR `q/Q` izolasyonu; non-BMP `beginbfrange`; `₺ → TL`; derin metadata temizliği, PDF/A ön kontrol, imza derinliği; ZIP/7z bomba ve MLK2 boyut tavanları; PDF.js & canvas GPU temizliği.
- **Güvenlik & Gizlilik:** Cross-origin HLS çerez soyma, FFmpeg header CRLF temizliği, IPv6 fail-closed, port duyarlı `localhost` + URL bağlı stream token, tanılama/log redaksiyon sertleştirmesi, `postMessage` origin & sandbox eşitleme.
- **Arayüz & Tema:** 21 tema token uyumu, 361px taşma/kırpma düzeltmesi, `break-all` temizliği, kısa arama yer tutucusu (`Araç ara…`), `font-mono-num`, yatay kaydırma fade ipucu, Kitaplık rozet/WebIDM URL sadeleştirmesi, Türkçe klasör simgesi.
- **CI / Release:** Artifact kotası dolduğunda Release yüklemesini engellemeyecek şekilde `continue-on-error: true` ve `retention-days: 3` eklendi.

## [1.4.9]

- PDF Doğrudan Düzenle WASM çekirdeği, çok fontlu düzenleme ve çevrimdışı paket altyapısı.
- Android MediaStore, arka plan servis ve indirme adım çubuğu iyileştirmeleri.
- Video Düzenleyici, Ayarlar ve genel hata düzeltmeleri.

## [1.4.7]

- Bağlantı İndirici kesit (trim), motor yönlendirme ve Java/MediaStore kararlılık düzeltmeleri.

## [1.4.5]

- Vercel Vite 8 / esbuild kurulum uyumu için `.npmrc` (`legacy-peer-deps=true`) eklendi.

## [1.4.3]

- IndexedDB kalıcılık, CORS, native FFmpeg, CropEditor boyut sınırı ve CI test düzeltmeleri.

## [1.4.1]

- `1.3.x` sonrası ilk `1.4` sürüm geçişi ve sürüm temizliği.

## [1.3.97]

- Genel kararlılık ve sürüm bakım güncellemesi.

## [1.3.93]

- Gelişmiş işlem ilerleme çubuğu (job progress) eklendi.

## [1.3.87]

- Video Düzenleyici özellik güncellemeleri.

## [1.3.83]

- Video Düzenleyici alt dock düzeni geri yüklendi ve ara sürümler birleştirildi.

## [1.3.77]

- Klip animasyonları ve görsel efekt paketi eklendi.

## [1.3.73]

- Klip animasyonları, 18 video efekti ve geliştirilmiş zaman çizelgesi jestleri eklendi.

## [1.3.67]

- Native APK güncelleyici bağlantısı düzeltildi, tarayıcı fallback'i kapatıldı ve uygulama simgesi eşitlendi.

## [1.3.57]

- TR/EN `i18n`, önbellek temizliği ve Vite precache düzeltmeleri.

## [1.3.53]

- Cihaz hazırlık zaman aşımı, büyük video oynatma koruması ve viewport zoom kilidi.

## [1.3.47]

- Video Düzenleyici arayüz optimizasyonları.

## [1.3.43]

- Genel bakım ve kararlılık güncellemesi.

## [1.3.37]

- Genel bakım ve kararlılık güncellemesi.

## [1.3.33]

- Video Düzenleyici QA düzeltmeleri ve snapshot bellek (OOM) koruması.

## [1.3.27]

- Instagram giriş engeli (WebView çerez köprüsü), YouTube `android_vr` ve Web doğrudan MP4 düzeltmeleri.

## [1.3.23]

- 13 ayrı kontrol edilebilir Tarayıcıda Yakala & İndirme Kalkanı modülü (DASH, başlıklar, reklam engelleyici, HLS checkpoint, bütünlük koruması).

## [1.3.3]

- HLS motor optimizasyonu.

## [1.2.93]

- Ayrıntılı işlem ilerleme ve bildirim desteği.

## [1.2.77]

- Otomatik video + ses birleştirme (muxing) eklendi.

## [1.2.73]

- Güçlendirilmiş indirme kuyruğu motoru.

## [1.2.67]

- Bağlantı İndirici ve canlı akış yakalama tarayıcısı yükseltildi.

## [1.2.63]

- `MorphEnginesPlugin.java` derleme düzeltmesi (`totalBytes` lambda).
