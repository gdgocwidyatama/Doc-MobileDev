---
title: "Sesi 5: REST API, JSON, OkHttp, Coil, WallpaperManager, R8 & Keystore"
description: "Panduan lengkap Sesi 5 Study Jam Mobile: pengenalan REST API dan JSON, integrasi OkHttp dan Coil, API internal Android WallpaperManager, optimasi rilis R8, pembuatan Keystore untuk Signed APK, dan pengumpulan proyek akhir."
---

## Gambaran Umum Sesi 5

Selamat datang di sesi penutup, **Sesi 5: Study Jam Mobile Development**!

Sesuai alur materi di kelas, kita mempelajari fondasi pertukaran data dari server terlebih dahulu, lalu langsung menyambungkan seluruh bagian tersebut ke aplikasi **LuminaWalls** hingga menjadi APK rilis yang kecil dan siap dipasang di HP:

1. **REST API & Pertukaran Data**: Bagaimana Client Android (Kotlin) dan Server Cloudflare Worker (TypeScript) bertukar data lewat endpoint HTTP.
2. **Mengenal JSON**: Struktur Object `{ }`, Array `[ ]`, Key-Value, tipe data JSON, serta tiga URL gambar di payload LuminaWalls (`thumbUrl`, `imageUrl`, `downloadUrl`).
3. **OkHttp & Coil**: Mengambil data JSON dari server dan menampilkan gambar dari URL dengan caching otomatis.
4. **API Internal Android (`WallpaperManager`)**: Memasang wallpaper langsung ke layar HP pengguna.
5. **Optimasi R8 & Keystore**: Mengaktifkan `isMinifyEnabled` dan `isShrinkResources` agar ukuran APK turun drastis, lalu membuat Keystore untuk menghasilkan Signed Release APK.
6. **Submit & Pull Request**: Mengumpulkan proyek akhir ke repositori GDGoC melalui Git Submodule.

---

## Ringkasan Konsep Teori

### 1. REST API & Pertukaran Data
**REST API** adalah standar aturan komunikasi antara aplikasi klien dan server melalui protokol HTTP:
- **Client**: Aplikasi Android di HP kita (ditulis dengan **Kotlin**).
- **Endpoint**: Alamat URL tujuan permintaan data (contoh: `https://lumiwalls.pavelc4.workers.dev/wallpapers`).
- **Server**: Cloudflare Worker di cloud (ditulis dengan **TypeScript**) yang mengirimkan katalog wallpaper.
- **Format yang Disepakati**: Meskipun bahasa pemrogramannya berbeda (Kotlin vs TypeScript), keduanya tetap nyambung karena bertukar data memakai format teks standar **JSON**.

### 2. Mengenal Format Data JSON
**JSON** (*JavaScript Object Notation*) dipakai di hampir semua REST API modern karena ukurannya ringkas (hanya membawa nilai data, tanpa tampilan antarmuka) dan mudah dibaca manusia.

Seluruh struktur JSON tersusun dari dua bentuk utama:
- **Object `{ ... }`**: Satu unit data berisi pasangan **Key** (label di sebelah kiri, wajib kutip ganda) dan **Value** (nilai di sebelah kanan).
- **Array `[ ... ]`**: Daftar beberapa nilai atau beberapa Object berurutan yang dipisahkan koma.

Enam tipe nilai (*Value*) di JSON:
- **String**: teks dalam tanda kutip ganda, contoh `"Resonance Chisa"` (untuk judul, author, URL).
- **Number**: angka tanpa kutip, contoh `20`.
- **Boolean**: `true` atau `false` untuk status atau kondisi.
- **Array**: daftar nilai berurutan `[ ... ]`.
- **Object**: objek bersarang `{ ... }`.
- **Null**: `null` jika nilainya belum tersedia.

Contoh payload dari server LuminaWalls yang membungkus Object di dalam Array (`items`):

```json
{
  "total": 20,
  "items": [
    {
      "id": "resonance-chisa",
      "title": "Resonance Chisa",
      "category": "wuthering-waves",
      "author": "pavelc4",
      "thumbUrl": "https://lumiwalls.pavelc4.workers.dev/img/resonance-chisa.b43b4459.thumb.webp",
      "imageUrl": "https://lumiwalls.pavelc4.workers.dev/img/resonance-chisa.b43b4459.webp",
      "downloadUrl": "https://lumiwalls.pavelc4.workers.dev/img/resonance-chisa.b43b4459.jpg"
    }
  ]
}
```

Fungsi tiga URL pada tiap item:
- **`thumbUrl`**: Gambar ukuran ringan untuk kartu di halaman depan (`HomeScreen`).
- **`imageUrl`**: Gambar resolusi tinggi untuk tampilan `PreviewScreen`.
- **`downloadUrl`**: Aset JPG siap pasang saat pengguna menekan tombol pasang wallpaper.

### 3. Alur OkHttp, Coil & Optimasi R8
- **OkHttp**: Bertugas sebagai kurir pengambil data JSON dari server Cloudflare Worker.
- **Coil**: Bertugas mengunduh gambar dari link URL dan menyimpannya ke cache HP (RAM dan Disk) agar scroll tetap lancar dan hemat kuota.
- **R8**: Compiler bawaan Android saat **Release Build** yang memangkas kode tidak terpakai (*Code Shrinking*), menghapus aset menganggur (*Resource Shrinking*), menyamarkan nama class (*Obfuscation*), dan mengoptimalkan struktur bytecode (*Optimization*). Di proyek LuminaWalls, R8 memangkas ukuran APK hingga **92.6%** (dari **23 MB** menjadi sekitar **1.7 MB**).

```mermaid
flowchart LR
    API["1. OkHttp<br/>Ambil Katalog JSON"] --> Coil["2. Coil<br/>Muat & Cache Gambar"]
    Coil --> WM["3. WallpaperManager<br/>Pasang ke Layar HP"]
    WM --> R8["4. R8 + Keystore<br/>APK Rilis Kecil & Signed"]
```

---

## Langkah 1: Pasang Dependensi OkHttp & Coil di `app/build.gradle.kts`

Buka berkas `app/build.gradle.kts` dan cari komentar berikut di blok `dependencies`:

```kotlin
    // TODO: [Session 5] Tambahkan Networking (OkHttp) & Image Loading (Coil) di bawah sini:
```

Tambahkan kedua dependensi berikut di bawahnya (jika `libs.coil.compose` sudah dipasang di Sesi 4, cukup tambahkan `libs.okhttp` saja agar tidak duplikat):

```kotlin
    implementation(libs.okhttp)
    implementation(libs.coil.compose)
```

Klik **Sync Now** di pojok kanan atas Android Studio dan tunggu hingga proses sinkronisasi selesai.

---

## Langkah 2: Pastikan Izin Akses di `app/src/main/AndroidManifest.xml`

Buka berkas `app/src/main/AndroidManifest.xml`.  
Cari komentar berikut di atas tag `<application>`:

```xml
    <!-- TODO: [Session 5] Capstone Showcase — Permissions untuk akses API & pasang wallpaper -->
```

Pastikan kedua izin berikut sudah ada:

```xml
    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.SET_WALLPAPER" />
```

- `INTERNET`: Mengizinkan aplikasi mengambil data API dan mengunduh gambar.
- `SET_WALLPAPER`: Mengizinkan aplikasi memanggil API internal Android untuk mengubah wallpaper perangkat.

---

## Langkah 3: Sambungkan Remote API di `WallpaperRepository.kt`

Buka berkas `app/src/main/kotlin/com/gdgoc/luminawalls/data/repository/WallpaperRepository.kt`.

### 3.1 Tambahkan Import di Bagian Atas
Tambahkan import jaringan, DNS, dan JSON berikut di bagian atas berkas:

```kotlin
import okhttp3.Dns
import okhttp3.OkHttpClient
import okhttp3.Request
import org.json.JSONObject
import java.net.InetAddress
import java.util.concurrent.TimeUnit
```

### 3.2 Pasang `cloudflareDns` dan `httpClient`
Tambahkan resolver DNS dan `httpClient` di dalam `object WallpaperRepository` (di bawah `private val scope = ...`).  
`cloudflareDns` memastikan aplikasi tetap bisa mengakses domain `*.workers.dev` meskipun diblokir oleh DNS bawaan ISP lokal:

```kotlin
    private val cloudflareDns = object : Dns {
        override fun lookup(hostname: String): List<InetAddress> {
            return if (hostname.endsWith("workers.dev")) {
                listOf(
                    InetAddress.getByAddress(hostname, byteArrayOf(104.toByte(), 21.toByte(), 69.toByte(), 51.toByte())),
                    InetAddress.getByAddress(hostname, byteArrayOf(172.toByte(), 67.toByte(), 204.toByte(), 229.toByte())),
                )
            } else {
                Dns.SYSTEM.lookup(hostname)
            }
        }
    }

    val httpClient: OkHttpClient = OkHttpClient.Builder()
        .dns(cloudflareDns)
        .connectTimeout(15, TimeUnit.SECONDS)
        .readTimeout(15, TimeUnit.SECONDS)
        .retryOnConnectionFailure(true)
        .build()
```

### 3.3 Panggil `loadWallpapers()` di Blok `init`
Cari komentar di dalam blok `init { ... }`:

```kotlin
        // TODO: [Session 5] Panggil loadWallpapers() saat menghubungkan API Cloudflare Worker di bawah sini:
        loadWallpapers()
```

### 3.4 Lengkapi `fetchWallpapersFromApi`
Cari komentar `TODO` di dalam `fetchWallpapersFromApi`, lalu ganti `emptyList()` di bawahnya dengan kode berikut:

```kotlin
        // TODO: [Session 5] Eksekusi HTTP request ke BASE_URL via OkHttp dan deserialisasi JSON array ke List<Wallpaper> di bawah sini:
        try {
            val urlString = if (category.isNullOrBlank() || category == "all") {
                "$BASE_URL/wallpapers"
            } else {
                "$BASE_URL/wallpapers?category=$category"
            }

            val request = Request.Builder()
                .url(urlString)
                .header("User-Agent", "LuminaWalls-App/1.0")
                .header("Accept", "application/json")
                .build()

            httpClient.newCall(request).execute().use { response ->
                if (response.isSuccessful) {
                    val jsonStr = response.body?.string().orEmpty()
                    val root = JSONObject(jsonStr)
                    val items = root.getJSONArray("items")
                    val result = mutableListOf<Wallpaper>()

                    for (i in 0 until items.length()) {
                        val item = items.getJSONObject(i)
                        val id = item.optString("id")
                        val title = item.optString("title")
                        val author = item.optString("author", "pavelc4")
                        val cat = item.optString("category", "all")
                        val imageUrl = item.optString("imageUrl")
                        val thumbUrl = item.optString("thumbUrl", imageUrl)
                        val downloadUrl = item.optString("downloadUrl", imageUrl)

                        result.add(
                            Wallpaper(
                                id = id,
                                title = title,
                                author = author,
                                category = cat,
                                imageUrl = imageUrl,
                                thumbUrl = thumbUrl,
                                downloadUrl = downloadUrl,
                                tags = if (cat.isNotBlank() && cat != "all") listOf(cat) else emptyList(),
                            )
                        )
                    }
                    if (result.isNotEmpty()) result else initialWallpapers
                } else {
                    initialWallpapers
                }
            }
        } catch (_: Exception) {
            initialWallpapers
        }
```

### 3.5 Perbarui State di `loadWallpapers`
Gulir ke fungsi `loadWallpapers(category: String = "all", randomize: Boolean = false)` dan lengkapi bagian `TODO`:

```kotlin
            // TODO: [Session 5] Panggil fetchWallpapersFromApi() dan perbarui _wallpapers.value di bawah sini:
            _isLoading.value = true
            val items = fetchWallpapersFromApi(category)
            _wallpapers.value = if (randomize) items.shuffled() else items
            _isLoading.value = false
```

<details>
<summary><strong>Opsi Cepat: Salin Seluruh Isi File WallpaperRepository.kt</strong></summary>

```kotlin
package com.gdgoc.luminawalls.data.repository

import com.gdgoc.luminawalls.data.model.Wallpaper
import kotlinx.coroutines.CoroutineScope
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.SupervisorJob
import kotlinx.coroutines.flow.MutableStateFlow
import kotlinx.coroutines.flow.StateFlow
import kotlinx.coroutines.flow.asStateFlow
import kotlinx.coroutines.launch
import kotlinx.coroutines.withContext
import okhttp3.Dns
import okhttp3.OkHttpClient
import okhttp3.Request
import org.json.JSONObject
import java.net.InetAddress
import java.util.concurrent.TimeUnit

object WallpaperRepository {

    private const val BASE_URL = "https://lumiwalls.pavelc4.workers.dev"
    private val scope = CoroutineScope(SupervisorJob() + Dispatchers.IO)

    private val cloudflareDns = object : Dns {
        override fun lookup(hostname: String): List<InetAddress> {
            return if (hostname.endsWith("workers.dev")) {
                listOf(
                    InetAddress.getByAddress(hostname, byteArrayOf(104.toByte(), 21.toByte(), 69.toByte(), 51.toByte())),
                    InetAddress.getByAddress(hostname, byteArrayOf(172.toByte(), 67.toByte(), 204.toByte(), 229.toByte())),
                )
            } else {
                Dns.SYSTEM.lookup(hostname)
            }
        }
    }

    val httpClient: OkHttpClient = OkHttpClient.Builder()
        .dns(cloudflareDns)
        .connectTimeout(15, TimeUnit.SECONDS)
        .readTimeout(15, TimeUnit.SECONDS)
        .retryOnConnectionFailure(true)
        .build()

    private val initialWallpapers = listOf(
        Wallpaper(
            id = "1",
            title = "Cyber Horizon",
            author = "Dimas",
            category = "Cyberpunk",
            tags = listOf("Cyber", "Minimalist"),
        ),
        Wallpaper(
            id = "2",
            title = "Sunset Bloom",
            author = "Ariya",
            category = "Nature",
            tags = listOf("Nature", "Sunset"),
        ),
    )

    private val _wallpapers = MutableStateFlow<List<Wallpaper>>(initialWallpapers)
    val wallpapers: StateFlow<List<Wallpaper>> = _wallpapers.asStateFlow()

    private val _isLoading = MutableStateFlow(false)
    val isLoading: StateFlow<Boolean> = _isLoading.asStateFlow()

    init {
        loadWallpapers()
    }

    suspend fun fetchWallpapersFromApi(category: String? = null): List<Wallpaper> = withContext(Dispatchers.IO) {
        try {
            val urlString = if (category.isNullOrBlank() || category == "all") {
                "$BASE_URL/wallpapers"
            } else {
                "$BASE_URL/wallpapers?category=$category"
            }

            val request = Request.Builder()
                .url(urlString)
                .header("User-Agent", "LuminaWalls-App/1.0")
                .header("Accept", "application/json")
                .build()

            httpClient.newCall(request).execute().use { response ->
                if (response.isSuccessful) {
                    val jsonStr = response.body?.string().orEmpty()
                    val root = JSONObject(jsonStr)
                    val items = root.getJSONArray("items")
                    val result = mutableListOf<Wallpaper>()

                    for (i in 0 until items.length()) {
                        val item = items.getJSONObject(i)
                        val id = item.optString("id")
                        val title = item.optString("title")
                        val author = item.optString("author", "pavelc4")
                        val cat = item.optString("category", "all")
                        val imageUrl = item.optString("imageUrl")
                        val thumbUrl = item.optString("thumbUrl", imageUrl)
                        val downloadUrl = item.optString("downloadUrl", imageUrl)

                        result.add(
                            Wallpaper(
                                id = id,
                                title = title,
                                author = author,
                                category = cat,
                                imageUrl = imageUrl,
                                thumbUrl = thumbUrl,
                                downloadUrl = downloadUrl,
                                tags = if (cat.isNotBlank() && cat != "all") listOf(cat) else emptyList(),
                            )
                        )
                    }
                    if (result.isNotEmpty()) result else initialWallpapers
                } else {
                    initialWallpapers
                }
            }
        } catch (_: Exception) {
            initialWallpapers
        }
    }

    fun loadWallpapers(category: String = "all", randomize: Boolean = false) {
        scope.launch {
            _isLoading.value = true
            val items = fetchWallpapersFromApi(category)
            _wallpapers.value = if (randomize) items.shuffled() else items
            _isLoading.value = false
        }
    }

    fun getWallpaperById(id: String): Wallpaper? {
        return _wallpapers.value.firstOrNull { it.id == id }
    }
}
```

</details>

---

## Langkah 4: Pasang Image Loader Coil di `NetworkImage.kt`

Buka berkas `app/src/main/kotlin/com/gdgoc/luminawalls/ui/components/NetworkImage.kt`.

```mermaid
flowchart LR
    UI["Layar LuminaWalls<br/>(Kirim link gambar)"] --> Coil["Coil"]
    Coil --> Cek{"Ada di Cache HP?"}
    Cek -->|"Ya (Instan)"| Show["Tampil di Layar"]
    Cek -->|"Tidak"| Net["Unduh via OkHttp<br/>dari Server"]
    Net --> Save["Simpan ke Cache HP"] --> Show
```

### 4.1 Tambahkan Import di Bagian Atas
Tambahkan import Coil dan `WallpaperRepository` berikut di bagian atas berkas:

```kotlin
import android.graphics.drawable.BitmapDrawable
import androidx.compose.ui.platform.LocalContext
import coil.ImageLoader
import coil.compose.SubcomposeAsyncImage
import coil.request.ImageRequest
import coil.request.SuccessResult
import com.gdgoc.luminawalls.data.repository.WallpaperRepository
```

### 4.2 Lengkapi `ImageCacheManager`
Tambahkan `getImageLoader` agar Coil memakai `WallpaperRepository.httpClient` (ikut terlindungi custom DNS), lalu lengkapi `loadImage` dengan `.allowHardware(false)` agar `Bitmap` bisa dibaca oleh `WallpaperManager`:

```kotlin
object ImageCacheManager {
    private var customLoader: ImageLoader? = null

    fun getImageLoader(context: Context): ImageLoader {
        return customLoader ?: synchronized(this) {
            customLoader ?: ImageLoader.Builder(context.applicationContext)
                .okHttpClient(WallpaperRepository.httpClient)
                .crossfade(true)
                .build().also { customLoader = it }
        }
    }

    suspend fun loadImage(context: Context, url: String): Bitmap? = withContext(Dispatchers.IO) {
        // TODO: [Session 5] Aktifkan pemuatan Bitmap menggunakan Coil di bawah sini:
        if (url.isBlank()) return@withContext null
        try {
            val loader = getImageLoader(context)
            val request = ImageRequest.Builder(context)
                .data(url)
                .allowHardware(false)
                .build()
            val result = loader.execute(request)
            if (result is SuccessResult) {
                (result.drawable as? BitmapDrawable)?.bitmap
            } else {
                null
            }
        } catch (_: Exception) {
            null
        }
    }
}
```

### 4.3 Pasang `SubcomposeAsyncImage` di `NetworkImage`
Cari komentar `TODO: [Session 5]` di dalam fungsi `NetworkImage`, lalu pastikan isinya memakai `imageLoader` dari `ImageCacheManager` (ganti `Box` statis jika masih ada):

```kotlin
    // TODO: [Session 5] Pasang Coil SubcomposeAsyncImage setelah menambahkan dependensi coil-compose di bawah sini:
    val context = LocalContext.current
    val imageLoader = ImageCacheManager.getImageLoader(context)

    SubcomposeAsyncImage(
        model = ImageRequest.Builder(context)
            .data(url)
            .crossfade(300)
            .build(),
        imageLoader = imageLoader,
        contentDescription = contentDescription,
        contentScale = contentScale,
        loading = {
            Box(
                modifier = Modifier
                    .fillMaxSize()
                    .background(MaterialTheme.colorScheme.surfaceContainerHigh),
            )
        },
        error = {
            Box(
                modifier = Modifier
                    .fillMaxSize()
                    .background(MaterialTheme.colorScheme.surfaceContainerHigh),
            )
        },
        modifier = modifier,
    )
```

<details>
<summary><strong>Opsi Cepat: Salin Seluruh Isi File NetworkImage.kt</strong></summary>

```kotlin
package com.gdgoc.luminawalls.ui.components

import android.content.Context
import android.graphics.Bitmap
import android.graphics.drawable.BitmapDrawable
import androidx.compose.foundation.background
import androidx.compose.foundation.layout.Box
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.material3.MaterialTheme
import androidx.compose.runtime.Composable
import androidx.compose.ui.Modifier
import androidx.compose.ui.layout.ContentScale
import androidx.compose.ui.platform.LocalContext
import coil.ImageLoader
import coil.compose.SubcomposeAsyncImage
import coil.request.ImageRequest
import coil.request.SuccessResult
import com.gdgoc.luminawalls.data.repository.WallpaperRepository
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.withContext

object ImageCacheManager {
    private var customLoader: ImageLoader? = null

    fun getImageLoader(context: Context): ImageLoader {
        return customLoader ?: synchronized(this) {
            customLoader ?: ImageLoader.Builder(context.applicationContext)
                .okHttpClient(WallpaperRepository.httpClient)
                .crossfade(true)
                .build().also { customLoader = it }
        }
    }

    suspend fun loadImage(context: Context, url: String): Bitmap? = withContext(Dispatchers.IO) {
        if (url.isBlank()) return@withContext null
        try {
            val loader = getImageLoader(context)
            val request = ImageRequest.Builder(context)
                .data(url)
                .allowHardware(false)
                .build()
            val result = loader.execute(request)
            if (result is SuccessResult) {
                (result.drawable as? BitmapDrawable)?.bitmap
            } else {
                null
            }
        } catch (_: Exception) {
            null
        }
    }
}

@Composable
fun NetworkImage(
    url: String?,
    contentDescription: String?,
    modifier: Modifier = Modifier,
    contentScale: ContentScale = ContentScale.Crop,
) {
    val context = LocalContext.current
    val imageLoader = ImageCacheManager.getImageLoader(context)

    SubcomposeAsyncImage(
        model = ImageRequest.Builder(context)
            .data(url)
            .crossfade(300)
            .build(),
        imageLoader = imageLoader,
        contentDescription = contentDescription,
        contentScale = contentScale,
        loading = {
            Box(
                modifier = Modifier
                    .fillMaxSize()
                    .background(MaterialTheme.colorScheme.surfaceContainerHigh),
            )
        },
        error = {
            Box(
                modifier = Modifier
                    .fillMaxSize()
                    .background(MaterialTheme.colorScheme.surfaceContainerHigh),
            )
        },
        modifier = modifier,
    )
}
```

</details>

---

## Langkah 5: Pasang Wallpaper dengan API Internal Android di `PreviewScreen.kt`

Buka berkas `app/src/main/kotlin/com/gdgoc/luminawalls/ui/screens/preview/PreviewScreen.kt`.  
Seluruh import yang dibutuhkan (`WallpaperManager`, `Button`, `CircularProgressIndicator`, `stringResource`, `R`, dll.) sudah tersedia di berkas template.

### 5.1 Tombol "Terapkan Wallpaper"
Cari baris komentar berikut di bagian `// --- 3. Bottom Apply Bar ---`, lalu tempel komponen `Button`:

```kotlin
            // TODO: [Session 5] Tulis komponen Button untuk memicu BottomSheet apply wallpaper di bawah sini:
            Button(
                onClick = {
                    haptic.performHapticFeedback(androidx.compose.ui.hapticfeedback.HapticFeedbackType.LongPress)
                    showBottomSheet = true
                },
                enabled = !isApplying,
                shape = RoundedCornerShape(27.dp),
                colors = ButtonDefaults.buttonColors(
                    containerColor = MaterialTheme.colorScheme.primary,
                    contentColor = MaterialTheme.colorScheme.onPrimary,
                ),
                contentPadding = PaddingValues(horizontal = 24.dp),
                modifier = Modifier
                    .fillMaxWidth()
                    .height(54.dp),
            ) {
                if (isApplying) {
                    CircularProgressIndicator(
                        color = MaterialTheme.colorScheme.onPrimary,
                        modifier = Modifier.size(20.dp),
                        strokeWidth = 2.5.dp,
                    )
                } else {
                    Row(
                        verticalAlignment = Alignment.CenterVertically,
                        horizontalArrangement = Arrangement.Center,
                    ) {
                        Icon(
                            imageVector = Icons.Rounded.Check,
                            contentDescription = null,
                            modifier = Modifier.size(20.dp),
                        )
                        Spacer(modifier = Modifier.width(8.dp))
                        Text(
                            text = stringResource(R.string.action_apply),
                            fontFamily = GoogleSansRounded,
                            fontWeight = FontWeight.Bold,
                            fontSize = 16.sp,
                        )
                    }
                }
            }
```

### 5.2 Eksekusi `WallpaperManager`
Gulir ke bagian `// --- 4. Apply Bottom Sheet ---`, lalu cari komentar `TODO` di dalam `withContext(NonCancellable + Dispatchers.IO)` dan tempel dua baris berikut:

```kotlin
                            // TODO: [Session 5] Tulis eksekusi WallpaperManager untuk mengubah wallpaper perangkat di bawah sini:
                            val wm = WallpaperManager.getInstance(appContext)
                            wm.setBitmap(bitmap, null, true, flag)
```

Saat pengguna memilih target di BottomSheet, nilai `flag` menentukan tujuan pemasangan:
- **Layar Utama**: `WallpaperManager.FLAG_SYSTEM`
- **Layar Kunci**: `WallpaperManager.FLAG_LOCK`
- **Keduanya**: `WallpaperManager.FLAG_SYSTEM or WallpaperManager.FLAG_LOCK`

---

## Langkah 6: Aktifkan R8 & Buat Keystore untuk Signed Release APK

Secara bawaan, perintah `./gradlew assembleRelease` hanya menghasilkan berkas `app-release-unsigned.apk` yang **tidak bisa langsung di-install** di HP Android sebelum ditandatangani dengan **Keystore**. Di langkah ini kita mengaktifkan R8 sekaligus membuat Keystore.

### 6.1 Aktifkan R8 di `app/build.gradle.kts`
Buka berkas `app/build.gradle.kts`, cari komentar berikut pada blok `buildTypes`:

```kotlin
        // TODO: [Session 5] Aktifkan optimasi R8 pada mode Release saat belajar rilis produksi
```

Ubah `isMinifyEnabled` dan `isShrinkResources` menjadi `true`:

```kotlin
        release {
            isMinifyEnabled = true
            isShrinkResources = true

            proguardFiles(
                getDefaultProguardFile("proguard-android-optimize.txt"),
                "proguard-rules.pro"
            )
        }
```

Klik **Sync Now** jika Android Studio memintanya.

### 6.2 Buat Keystore & Build Signed APK (Cara Android Studio — Paling Mudah)
1. Di menu bar atas Android Studio, klik **Build** -> **Generate App Bundles or APKs** -> **Generate Signed Bundle / APK...** (atau **Generate Signed App Bundle / APK...**).
2. Pilih **APK**, lalu klik **Next**.
3. Di bagian *Key store path*, klik **Create new...** untuk membuat file Keystore baru:
   - **Key store path**: Pilih folder penyimpanan di luar repo Git (misalnya `~/luminawalls-release.jks`), atau pastikan file `.jks` tidak ikut ter-commit ke GitHub.
   - **Password** & **Confirm**: Buat password Keystore (minimal 6 karakter, catat baik-baik).
   - **Alias**: Isi misalnya `luminawalls`, lalu isi **Password** key yang sama.
   - **Validity (years)**: Biarkan `25`.
   - **Certificate**: Isi minimal kolom **First and Last Name** (misal nama kamu) dan **Country Code** (`ID`).
   - Klik **OK**.
4. Pastikan **Remember passwords** boleh dicentang jika ingin praktis, lalu klik **Next**.
5. Pilih Build Variant **`release`**, lalu klik **Create**.
6. Setelah selesai, klik tautan **locate** di notifikasi pojok kanan bawah Android Studio untuk membuka folder `app/release/app-release.apk`.

### 6.3 Opsi Alternatif: Buat Keystore via Terminal (`keytool`)
Jika kamu lebih suka membuat Keystore lewat Terminal dan menyambungkannya ke `app/build.gradle.kts`:

1. Buat file Keystore (simpan di luar folder proyek atau tambahkan `*.jks` ke `.gitignore`):
   ```bash
   keytool -genkey -v -keystore ~/luminawalls-release.jks -keyalg RSA -keysize 2048 -validity 10000 -alias luminawalls
   ```
2. Tambahkan blok `signingConfigs` di atas `buildTypes` pada `app/build.gradle.kts`, lalu pasang `signingConfig = signingConfigs.getByName("release")` di dalam `release { ... }`:
   ```kotlin
   signingConfigs {
       create("release") {
           storeFile = file("/path/ke/luminawalls-release.jks")
           storePassword = "password-kamu"
           keyAlias = "luminawalls"
           keyPassword = "password-kamu"
       }
   }

   buildTypes {
       release {
           isMinifyEnabled = true
           isShrinkResources = true
           signingConfig = signingConfigs.getByName("release")
           proguardFiles(
               getDefaultProguardFile("proguard-android-optimize.txt"),
               "proguard-rules.pro"
           )
       }
   }
   ```
3. Jalankan build rilis lewat Terminal:
   ```bash
   ./gradlew assembleRelease
   ```
   Hasilnya berada di `app/build/outputs/apk/release/app-release.apk` dan sudah siap di-install langsung ke HP fisik.

> **Penting:** Jangan pernah meng-upload file `.jks` atau password Keystore ke repositori GitHub publik.

---

## Uji Coba di HP Fisik

1. Install berkas `app-release.apk` (atau jalankan lewat tombol **Run 'app'** dengan USB Debugging aktif).
2. **Cek Home Screen**: Pastikan katalog wallpaper online dari server Cloudflare Worker muncul dan proses scroll tetap lancar.
3. **Cek Ukuran APK**: Bandingkan ukuran `app-debug.apk` (puluhan MB) dengan `app-release.apk` (sekitar beberapa MB saja berkat R8).
4. **Cek Fitur Ganti Wallpaper**:
   - Ketuk salah satu wallpaper untuk masuk ke `PreviewScreen`.
   - Ketuk tombol **Terapkan Wallpaper**, pilih **Layar Utama** (atau **Layar Kunci**).
   - Tunggu indikator loading selesai, lalu cek layar HP kamu: wallpaper sekarang benar-benar berubah.

---

## Simpan Checkpoint & Pengumpulan Capstone (Submit & PR)

Pastikan seluruh perubahan sudah tersimpan di repositori GitHub pribadi kamu yang bersifat **Public** (jangan ikut sertakan file `.jks` jika ada):

```bash
git status
git add .
git commit -m "feat(sesi-5): complete remote api, coil, wallpapermanager, and r8 release"
git push origin main
```

### Alur Pengumpulan Proyek Akhir (Git Submodule)
1. Buka portal pengumpulan di [GitHub gdgocwidyatama/Substitution-MobileDev](https://github.com/gdgocwidyatama/Substitution-MobileDev), lalu klik **Fork** ke akun GitHub pribadimu.
2. Clone repositori hasil fork tersebut dan buat branch baru:
   ```bash
   git clone https://github.com/username-kamu/Substitution-MobileDev.git
   cd Substitution-MobileDev
   git checkout -b submit/nama-lengkap-kamu
   ```
3. Daftarkan repositori `luminawalls` kamu sebagai Git Submodule di folder `submissions/<nama-kamu>`:
   ```bash
   git submodule add https://github.com/username-kamu/luminawalls.git submissions/nama-lengkap-kamu
   ```
4. Commit, push, lalu ajukan **Pull Request** ke branch `main` di repositori panitia (lengkapi screenshot aplikasi dan file `app-release.apk` sesuai template PR).

Aplikasi **LuminaWalls** kamu sekarang selesai dibangun dari nol hingga siap rilis.
