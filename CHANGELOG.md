# Sürüm Geçmişi

## [1.4.11] - Release

**`v1.4.11-beta.1` → `v1.4.11-beta.11` serisinin tamamını birleştiren kararlı sürüm:**

- **Veri Kaybı & Yarış Koruması:** IDB kota doluluğunda sahte "Proje kaydedildi" ve kurtarma taslağı silinmesi önlendi (`S-01`); kuyrukta çift başlatma ve iptal sonrası `done` işaretleme yarışları kapatıldı (`R-01`, `R-02`, `R-05`); `deleteClipKeepGap`/`deleteClipRipple` yetim ayrılmış ses düzeltildi (`R-06`).
- **Video Düzenleyici & Ses/FFmpeg:** Klip maskesi önizleme/export 100× birim farkı düzeltildi (`B-01`); gecikmeli harici seste fade zarfı `adelay` öncesine alındı (`B-02`); ses ayırma senkronu ve ortalanmış yumuşak kadraj kırpma (`beta.9`, `beta.10`); Ses → MP4 boyut optimizasyonu (`15 fps / veryfast / -crf 30 / -maxrate 350k`); arka planda rAF/ChromaKey durdurma (`M-01`); ID3 düşük bellek (`M-02`); slayt/altyazı/boyut tahmini düzeltmeleri (`B-07`, `B-09`, `B-10`, `B-13`).
- **Bağlantı İndirici, Kesit & WebIDM:** Android kesit önceliği **`ytdlp_native → newpipe → builtin`**; NewPipe çift akışlı uzak kesit A/V ses kayması ve `audioOnly` trim düzeltmesi; `Mb/s` vs `MB/s` 8× hız hatası (`B-11`); HLS `BYTERANGE`/`EXT-X-MAP` + sessiz video uyarısı (`B-12`); Scoped Storage `MediaStore.Downloads` + yetim `IS_PENDING=1` temizliği (`AD-05`, `N-01`); `Locale.ROOT` ve tek prefs dosyası (`N-03..N-05`).
- **PDF, Belge & Arşiv:** Çok fontlu satır kayma/çiftlenme ve Undo/Redo seçim kutusu düzeltmesi (`beta.10`); kayıt sonrası **Kaydedilen PDF Önizlemesi** (`beta.7`); çoklu Form XObject klon & COW redaksiyon (`B-03`, `B-04`); OCR `q/Q` izolasyonu (`B-05`); non-BMP `beginbfrange` (`B-06`); `₺→TL` (`B-08`); derin metadata temizliği, PDF/A ön kontrol, imza derinliği (`S-05..S-07`); ZIP/7z bomba ve MLK2 boyut tavanları (`M-03`, `M-04`); PDF.js & canvas GPU temizliği (`M-05`, `M-06`).
- **Güvenlik & Gizlilik:** Cross-origin HLS alt playlist çerez soyma (`G-01`), FFmpeg header CRLF temizliği (`G-02`), IPv6 fail-closed (`G-03`), port duyarlı `localhost` + URL bağlı `?st=` HMAC token (`G-04`), tanılama/log redaksiyon sertleştirmesi (`G-05`, `G-06`), `postMessage` origin & sandbox eşitleme (`G-07..G-09`), `Content-Encoding` / `xhtml/svg` koruması (`S-08`, `S-09`).
- **Arayüz & 361px/21 Tema Cilası:** `ExperimentalToolLauncher` ve modal token uyumu (`DS-02`, `DS-07`, `DS-16`, `DS-22`, `DS-23`); kısa arama yer tutucusu (`DS-04`); `font-mono-num` (`DS-06`); `break-all` temizliği (`DS-03`, `DS-10`, `DS-11`); yatay kaydırma fade ipucu (`DS-01`, `DS-09`, `DS-20`); Kitaplık rozet/WebIDM URL sadeleştirmesi (`DS-12..14`, `DS-17..19`, `DS-21`, `DS-24`); Türkçe klasör simgesi (`U-03`).
- **CI / Release:** `build-apk.yml` artifact kotası dolduğunda Release yüklemesini engellemeyecek şekilde `continue-on-error: true` + `retention-days: 3` eklendi.

## [1.4.9-beta] - Consolidated Beta Series

`v1.4.9-beta.1` → `v1.4.9-beta.37` arasındaki tüm 1.4.9 beta sürümlerinin birleştirilmiş özet etiketi (`v1.4.9-beta.37` üzerine mühürlendi).

## [1.4.11-beta.11] - Pre-release

- **Veri kaybı & yarış (Dalga 1):** IDB kota dolunca sahte "Proje kaydedildi" ve taslak silme önlendi (`S-01`); kuyrukta çift başlatma ve iptal sonrası `done` işaretleme yarışları kapatıldı (`R-01`, `R-02`, `R-05`); video maskesi önizleme/export 100× farkı düzeltildi (`B-01`); harici ses fade zarfı `adelay` öncesine alındı (`B-02`).
- **Güvenlik:** Cross-origin HLS alt playlist çerez sızıntısı, FFmpeg header CRLF enjeksiyonu, IPv6 fail-open, port duyarlı localhost + URL bağlı stream token, `postMessage('*')`, log/tanı redaksiyonu (`G-01..G-09`, `S-08`, `S-09`).
- **Android:** MediaStore yetim `IS_PENDING=1` temizliği, FGS sayaç sızıntısı, `Locale.ROOT`, tek prefs dosyası (`N-01`, `N-03..N-05`).
- **PDF / Arşiv:** Çoklu Form XObject klon & redaksiyon, OCR katmanı `q/Q` izolasyonu, surrogate `beginbfrange`, `₺→TL`, derin metadata temizliği, PDF/A ön kontrol, imza derinliği, ZIP/7z bomba ve MLK2 tavanları, PDF.js/canvas temizliği (`B-03..B-08`, `S-03`, `S-05..S-07`, `M-03..M-06`).
- **Video / Ses / İndirici:** Arka planda oynatma durdurma, ID3 düşük bellek, slayt/altyazı kayması, boyut tahmini, `Mb/s` 8× hız hatası, HLS `BYTERANGE`/`EXT-X-MAP`, sessiz-video uyarısı, yetim ayrılmış ses (`M-01`, `M-02`, `B-07`, `B-09..B-13`, `R-03`, `R-04`, `R-06..R-08`).
- **Arayüz:** 21 tema token uyumu, 361px taşma/kırpma, `break-all` temizliği, kısa arama yer tutucusu, `font-mono-num`, kaydırma ipucu, dokunma alanları (`DS-01..DS-24`, `U-01`, `U-03`).
- **Test:** 351/351 geçti.

## [1.4.11-beta.10] - Pre-release

- **PDF Doğrudan Düzenle — Çok Fontlu Satır Kayma/Çiftlenme Düzeltmesi:** `extractEditableTextLines` (`pdfTextEdit.ts`) aynı satırdaki farklı `fontName` veya `fontSize` (>0.6 pt) parçalarını tek blokta birleştirmeyi bıraktı. Kalın etiket + normal değer satırlarında (ör. `Boğaziçi Kurumlar V.D.: 265 017 9910`, `Web Sitesi :www.d-market.com.tr`) düzenleme artık sağa kaymıyor veya çiftlenmiyor.
- **PDF Doğrudan Düzenle — Seçim Kutusu & Geri Al/Yinele:** `activeTextareaWidthPt` (`PdfDirectEditModal.tsx`) düzenleme başında sıkı (`boxWidthPt + 8`) kalacak şekilde daraltıldı (imza/yan sütun taşması önlendi). `handleUndo` ve `handleRedo` artık kaydedilmemiş taslak taşımayan veya doğrudan etkilenen `activeEdit` seçim kutusunu temizliyor.
- **Video Düzenleyici:** `speed` butonu `speedRamp` destekli `clipTimelineDuration` hesabına geçirildi (`VideoEditor.tsx`); kadraj kırpma önizlemesine yumuşak `transform` geçişi eklendi (`PreviewMonitor.tsx`).
- **Ses → MP4 Boyut Optimizasyonu:** `ffmpegOps.ts` içinde `audio_convert` (MP4) ve `audio_to_video` `24 fps / ultrafast` yerine `15 fps / veryfast / -crf 30 / -maxrate 350k / -bufsize 700k / -b:a 128k` olarak ayarlandı (`yuv420p` ve `+faststart` korundu).
- **Test:** `wave5-beta5-fixes.test.mjs` içindeki `audio_to_video` penceresi güncellendi (351/351 geçti).

## [1.4.11-beta.9] - Pre-release

- **Video Düzenleyici — Ses Ayırma Senkronu:** `VideoEditor.tsx` içindeki 3 ses ayırma yolunun tamamında (`detachOriginalAudioClip`, `handleSplitAtPlayhead`, ses kırpma ayırması) `(sourceEnd - sourceStart) / speed` yerine `clipTimelineDuration(vc)` ve etkin oynatma hızı (`rawSpan / spanSec`) kullanıldı; eksik `detachedFromVideoClipId: vc.id` bağlantıları eklendi.
- **Video Düzenleyici — Kadraj Kırpma Önizlemesi:** `PreviewMonitor.tsx` içinde `customCropClipPath` yerine kırpılan alanı **ortalamalı ve orantılı ölçekli** gösteren `customCropStageStyle` (`translate(50%, 50%) scale(s) translate(-cx%, -cy%)` + `clipPath`) eklendi; geçiş katmanı, V1 video ve önce/sonra karşılaştırma katmanlarının tamamında uygulandı.
- **Test:** `tests/beta9-ve-detach-crop.test.mjs` eklendi.

## [1.4.11-beta.8] - Pre-release

- **Android derleme düzeltmesi:** `MorphEnginesPlugin.java` içinde `beta.7` düzenlemesi sırasında yanlışlıkla 6 ilgisiz `catch (Exception ignored) {}` bloğuna eklenen `emitNewPipeProgress(processId, ...)` kaldırıldı; uyarı yalnızca `downloadHlsToMp4` (L11572) içinde bırakıldı.

## [1.4.11-beta.7] - Pre-release

- **Paket 1 (Android, HLS & PDF kritik kalkanı):** `AD-05` API 29+ yazma probu ve `MediaStore.Downloads.insert` (`IS_PENDING 1→0`) yardımcısı; `AD-07` `IS_PENDING = 0`, tam klasör eşleme ve göreli yol tekilleştirme; `DL-16a..d` `CipherInputStream` 64 KB akış, 16 B AES anahtar kontrolü, şifreli `EXT-X-MAP`, `long mediaSeq` ve `KEYFORMAT` reddi; `DL-18a..c` Muxed 4 bayrak, `HTTP 410` hızlı hata ve ayrı ses uyarısı; `DL-20` Range `200 OK` akış iptali ve `'no-etag'` koruması; `PD-02` PDF/A-2b gerçek hata kontrolü; `PD-03` `/ByteRange` ön/son fazla bayt tespiti; `PD-06` paylaşılan Form XObject COW redaksiyonu.
- **Paket 2 & PDF Önizleme:** `PdfDirectEditModal` içinde kayıt sonrası **Kaydedilen PDF Önizlemesi** (`Düzenlemeye Dön` / `Onayla ve Kaydet`); `VE-22`, `VE-26b`, `VE-28..31`, `VE-33`, `VE-35`, `VE-37`; `PD-04`, `PD-05`, `PD-08`, `PD-09`; `IM-04`, `IM-05`, `IM-07`, `IM-08`, `IM-09`; `SC-01..04`, `SC-06`.
- **Paket 3 (Açılış hızı, bellek & cilalar):** `PF-04` `vite.config.ts` `modulePreload` üzerinden `vendor-ffmpeg`/`ffmpegOps` kaldırıldı (`PRELOAD_HITS=0`); `PF-01..03` LRU 64 ve kaynak temizliği; `AD-11` (uyarlı), `AD-14`, `DL-19`, `DL-22..24`.
- **Paket 4 (UX & `default: false` bayraklar):** `UX-02` kuyruk banner `Devam Et` etiketi, `UX-04` arama boş durum `Tümünde ara`/`Temizle`, `UX-07` `TimelineWaveformSvg` `useMemo`; `OZ-01..03` (`default: false`, normal `Ayarlar` dışı).
- **Test:** 349/349 geçti (`paket1-beta6-critical`, `paket2-beta6-security`, `paket3-beta6-perf`, `paket4-beta6-ux`).

## [1.4.11-beta.6] - Pre-release

### Fixed (Paket A Çekirdek — Scoped Storage MediaStore, HLS/Token & Timeline)
- **Android 11–16 Scoped Storage (`AD-05`):** `listPublicMorphFiles` artık API 29+ cihazlarda `MediaStore.Downloads.EXTERNAL_CONTENT_URI` (`RELATIVE_PATH LIKE 'Download/Morph%'`) sorgusuyla diskte yeniden kurulum sonrası görülemeyen dosyaları da `contentUri` ile eksiksiz listeler.
- **HLS/Token Güvenliği (`DL-16`, `DL-18`):** `parseHexIv` tırnaklı/bozuk `IV=` değerlerinde `NumberFormatException` atmadan güvenli temizleme ve uzunluk doğrulaması yapar; `tokenRefresh` başarılı yenileme sonrası `attempt` sayacını tüketmez (`attempt--`).
- **Video Zaman Çizelgesi (`VE-11`, `VE-12`):** Ters + hız rampalı klipte sol kenar kırpma (`trimVideoClipHandle`) doğrudan `sourceOffsetToTimelineOffset(c, deltaSrc)` kullanacak şekilde düzeltildi; `PipLayerVideo` ters oynatma efektine `pipClip.speedRamp` bağımlılığı eklendi.

## [1.4.11-beta.5] - Pre-release

### Fixed (Paket A Cilaları & Güvenlik Sıkılaştırması)
- **Android Native & Başlık Güvenliği (`AD-13b`, `DL-19b`, `AD-10`):** `downloadWithYtDlp` ve `downloadHlsToMp4` yollarında da `parseSafeExtraHeaders` zorunlu kılındı; `CachedHlsManifest` `finalUrl` alanıyla redirect korunumu eklendi; `nativeBridge.ts` Android 13+ `media` izin durumu raporlaması netleştirildi (manifest `READ_MEDIA_*` beyanları gerçek cihaz testine bırakıldı).
- **Video & Ses Çıktı Eşliği (`VE-18`, `VE-22`, `VE-26b`, `VE-27`):** FFmpeg `acompressor` `makeup=2` canlı DSP önizlemesiyle eşitlendi (6 dB fark giderildi); `audio_to_video` MP4 çıktısına `-pix_fmt yuv420p -movflags +faststart` eklendi; `video_storyboard` `scale=320:-2` ile tek-sayı piksel koruması eklendi; `exportAudioProBlob` native hata logu ve WASM öncesi 350 MB boyut koruması eklendi.

## [1.4.11-beta.4] - Pre-release

### Fixed & Improved (Dalga 2, 3 & Seçici Dalga 4 — Bellek/OOM, Android Native, Sniffer, Sunucu & WYSIWYG)
- **Bellek, OOM & Akıcılık (`PF-01..PF-07`):** 4–6 GB RAM Android'de 200+ MB videolarda waveform & sessizlik PCM RAM tavanı 45–60 MB'a indirildi (Stage-1 `stsz` varsa >35 MB mobilde gereksiz PCM decode atlanır); `liveAudioDsp` `detachLiveAudioDsp` + `VideoEditor` unmount'ta `AudioContext` serbest bırakma eklendi; `getFFmpeg` ~32 MB WASM Core Blob URL sızıntısı kapatıldı; `libraryDb.registerCachedPreviewUrl` ile indirici `ObjectURL` takibi eklendi; `JobOverlay` 2 sn telemetri throttle + gizli/duraklatılmışken 60fps rAF/interval durdurma ve fallback'te stepper sıfırlama eklendi; `TimelineWaveformSvg` `React.memo` ve `RgbScopeCanvas` 100ms throttle + unmount temizliği eklendi; `filmstripEngine` timeout sonrası bozuk `<video>` sıfırlaması eklendi.
- **Android Native, Sniffer & Sunucu Güvenliği (`AD-07..09`, `AD-11`, `AD-13..14`, `DL-15..21`, `GH-09`):** `downloadUrlToDisk` tutarlı `file://` URI (+ `contentUri`), `trimDownloadedMedia` alt klasör koruması, Türkçe/emoji code-point & ≤180 UTF-8 bayt dosya adı kısaltması, Share chooser `ClipData` + `FLAG_GRANT_READ_URI_PERMISSION`, `isHostInAllowlist` thread-safe kopya, DASH `<ContentProtection` DRM koruması + en yüksek `bandwidth` seçimi + `autoSubFolder` + `parseSafeExtraHeaders`, `verifyDownloadedMediaIntegrity` BOM/XML/`#EXTM3U`/bozuk boyut koruması, `NET_CAPABILITY_VALIDATED` captive portal koruması, `server.ts` cross-origin `X-Morph-Token` temizliği + `http,tcp,crypto` whitelist + stderr header redaksiyonu, `rangeChunkDownloader` non-206 abort ve 100+ alan adlı `MORPH_SHIELD_AD_DOMAINS` yerel reklam kalkanı eklendi.
- **Video Düzenleyici, Kuyruk & Motor Matrisi (`DL-06`, `DL-09`, `VE-08..09`, `VE-19..23`, `VE-26..27`, `AD-04`, `KT-08`):** Kuyruk `/bağlantı/` kalıcı hata retry hatası düzeltildi; geo-block/private/bot hata sınıfları eklendi; `VideoEditor` Undo/Redo `hasUnsavedChanges` ve `handleApplyClipAnimToAll`/`handleApplyStyleRecipe` korumaları eklendi; `exportMorphPackage` yalnızca aktif proje medyalarını paketler; `mergeDualSubtitles` kenar teması çoğalmasını önler; `estimateOutputFileSizeBytes` GIF/WebM/MediaCodec ile hizalandı; `autoCaptionEngine` sessiz videoda WebView RAM fallback'ini kesti; `detectVideoSceneAndBlackFrames` iptal/watchdog eklendi; `engineCapabilities.ts` tek kaynaklı motor yetenek matrisi eklendi.

## [1.4.11-beta.3] - Pre-release

### Fixed (Dalga 1 — Video Düzenleyici, Bağlantı İndir & Android Native Kritik Düzeltmeler)
- **Video Düzenleyici & Önizleme (`VE-01..05`, `VE-25`):** Özel saatten (boşluk/donuk kare/ters) aynı kaynağın normal klibine geçişte playhead donması giderildi (farklı kaynaklarda eski `currentTime` taşınmaz); 1440p/4K metin/şekil/maske/filigran PNG tuvalleri orantılı tek ölçekle kareleşmeden üretilir; rampalı klip bölünmesinde lokal hız ve keyframe sınırları korunur; `PreviewMonitor` portre 16:9 kareleşmesi `ResizeObserver + fitAspect` ile düzeltildi; `StyleFxMiniTimeline` `pointercancel` hayalet FX ve `NaN` süre koruması eklendi; `morph:prefs-sync` çift yönlü hale getirildi.
- **FFmpeg Export & Efekt Hattı (`VE-03`, `VE-13..16`, `AD-01..03`):** `fitMode='blur'` ön katmanındaki opak siyah `pad` kaldırıldı; PiP klip animasyonları şeffaf RGBA + `pipW×pipH` boyutuna uyarlandı; PiP blend modunda sonsuz kare kilidi (`:shortest=1` + sınırlı süre) çözüldü; sessiz ana video + kısa sesli PiP + harici müzik kırpılması `,apad` ile önlendi; `video_snapshots`, `video_split` ve `extract_audio` Android native-first + boyut/watchdog korumasına alındı; `h264_mediacodec` sessiz CRF/preset ezmesi ve 3× tekrar kodlama kapatıldı, 10-bit FX `blend` girişleri `yuv420p`'ye sabitlendi.
- **Bağlantı İndir, Android FGS & Sunucu Güvenliği (`DL-01..05`, `DL-12`, `DL-13`, `AD-06`):** Duraklat (`Pause`) artık `'paused'` nedeni ile `.morphpart` dosyasını korur; `tokenRefresh` açıkken 401/403/410 hatalarında kısmi dosya silinmez; `dlProxyUrl` proxy'siz fallback ve kısa devre sızıntısı kapatıldı; `strictAudio: true` mux hatası yutulmadan fallback'e yönlendirilir; Pro varsayılan metadata bayrakları açıkça seçili `NewPipe`/`Cobalt` motorunu ezmez; Android 0-bayt native dosyalar Video Editör/Ses Stüdyosu ve kuyruk tariflerine güvenle aktarılır; `/api/download-range` semafor + 16 MB non-206 tavanı eklendi; Android 15/16 `MorphDownloadService` `onTimeout` ve `ACTION_PROGRESS` çökme koruması eklendi.

## [1.4.11-beta.2] - Pre-release

### Changed & Fixed
- **Ayarlar & Temalar Ergonomisi:** `Görünüm` ve `İndirmeler` gereksiz alt sekmeleri kaldırıldı; `Stüdyo`, `Deneysel` ve `Sistem` alt sekmeleri üst sekmelerle çakışmayan tek satır simge barına indirildi (`Sistem`: `Genel & Bilgi` + ayrı `Depolama`, `Rehber ve Sık Sorulanlar` varsayılan görünür). Daraltılmış **Temalar** şeridi genişletmeden doğrudan yatay kaydırmalı (dokunmatik + fare sürükle/tekerlek) hale getirildi.
- **Deneysel Kapı Düzenlemeleri:** `Tam Yedek (JSON)` ve `Paylaşılabilir Kurulum` (`expBackupAdvancedExport`, Slot 23) ile İndirici üst araç çubuğundaki `Kurtarma, Çerez & Kurallar` çekmecesi (`expDlShowExtrasDrawer`) varsayılan kapalı deneysel anahtarlar altına alındı.
- **Açılır Çark (WheelMenu) Geometri Motoru (`wheelMenuGeometry.ts`):** Tüm 6 açılır çark stili (`Klasik`, `Stüdyo`, `Halka`, `Minimal`, `8gen`, `Geometrik`) ve `28×28` önizleme simgeleri tek saf geometri motoruna bağlandı; `Klasik` ve `Stüdyo` orijinal göbek/dış kenar oranlarını koruyarak tüm dikişlerde (yatay `Fotoğraf` – `Dosya Seç` ve `Kitaplık` – `Sunucu` dahil) eşit açıklık ve `geometricPrecision` keskinliğine kavuşturuldu; `Halka` ve `Minimal` stillerindeki saat 12 `359.9°` halka dikişi kaldırıldı; `8gen` / `Geometrik` çokgen çarklarda gerçek çokgen sınırına oturan dokunma algılaması ve ağırlık merkezli etiket hizalaması eklendi.

## [1.4.11-beta.1] - Pre-release

> Arşivlenen seri: `v1.4.9-beta.1` .. `v1.4.9-beta.37` → [docs/archive/CHANGELOG_1.4.9-beta.md](docs/archive/CHANGELOG_1.4.9-beta.md) (git etiketi: `archive/1.4.9-beta-end`).

### Added & Fixed (Waves 1–5 Complete Audit Overhaul)
- **Wave 1 — Critical Security & Data Protection (`A-01`, `A-07`, `H-05..H-08`, `H-34`, `H-35`):** Pre-installer streaming SHA-256 APK verification (fail-closed, app-private dirs only), non-truncating DASH/Mux partial resume, `/CropBox` + `/Rotate` mapping in live WASM PDF preview, blank-page insertion remapping, shared encrypted-PDF guard across all mutating PDF tools, fail-closed signature verification, HLS relay magic-byte SSRF protection & cross-origin credential stripping, and loopback default bind when `MORPH_API_TOKEN` is unset.
- **Wave 2 & 3 — Android Stability, UX, Performance & PWA (`A-02..A-15`, `H-01..H-04`, `H-09..H-33`, `H-36..H-43`, `P-01..P-07`, `İ-01..İ-10`, `Ö-01..Ö-08`):** Foreground service lifecycle hardening, `autoSubFolder` subfolder scanning + `relPath`, native `POST_NOTIFICATIONS` bridge, Sniffer auth headers & live shield badge, synchronized multi-part `tokenRefresh`, DASH/HLS resilience, PDF Italic preservation / Redo / Ink eraser / two-finger pinch-zoom / single Tesseract worker / visual compare diff / encrypted ZIP extraction via `7z-wasm`, Android WAV RIFF parser, 4K Beat/Multicam OOM guards, unified 19-slider color grading, zip-bomb pre-checks, EXIF orientation + ICC preservation, Trash→Restore thumbnail fix, `>100 MB` ephemeral save banners, PWA `.wasm` offline caching & `-4.65 MiB` precache reduction, `React.memo` + isolated progress timer, ObjectURL/canvas/drag cleanup, tool presets, WheelMenu HUD/haptics, filename token chips, zero-secret shareable setups, and queue pipeline chaining.
- **Wave 4 — Zero-Bloat Capability Upgrades (`G-01..G-08`):** WebCodecs hardware-acceleration probe (`hwMediaMuxer.ts`), offline adaptive voice denoiser (`neuralDenoiseWorklet.ts`), deterministic AVIF/WebP/JPEG binary-search encoder (`wasmImageCodecs.ts`), universal 1D/2D barcode engine (`barcodeEngine.ts`), calligraphic ink & signature SVG builder (`inkStrokeBuilder.ts`), OpenCV-free 4-corner perspective document scanner (`docPerspectiveScanner.ts`), offline PNG/JPG→SVG tracer (`rasterToSvg.ts`), and ID3v2/FLAC/WAV/M4A/Ogg metadata reader (`audioMetadataReader.ts`).
- **Wave 5 — Strategic Foundations (`K-01..K-08`):** Opt-in local AI runtime probe (`localAiRuntime.ts`), QR-paired WebRTC encrypted transfer (`localBeamTransfer.ts`), disposable PDF WASM worker handle (`morphPdfCoreWorker.ts`), `useSyncExternalStore` job store (`jobStore.ts`), OPFS streaming library storage (`opfsLibraryStore.ts`), and standalone PDF/A-2b pre-flight validator (`pdfArchivalPreflight.ts`).
