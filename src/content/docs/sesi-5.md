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

## Langkah 0: Perbaikan Bug Sesi 4 (`ContributorRepository.kt` & `HomeScreen.kt`)

Sebelum masuk ke fitur baru Sesi 5, kita bereskan dulu bug dari Sesi 4 yang membuat daftar kontributor tidak tampil di halaman Contributors:

### 0.1 Perbaiki `ContributorRepository.kt`
Buka berkas `app/src/main/kotlin/com/gdgoc/luminawalls/data/repository/ContributorRepository.kt`:

1. Pastikan `DEFAULT_REPO_URL` mengarah ke repositori publik yang memiliki kontributor:
   ```kotlin
   // TODO: [Session 4] Masukkan URL repositori GitHub LuminaWalls kamu di bawah sini:
   const val DEFAULT_REPO_URL = "https://github.com/pavelc4/auriya"
   ```
2. Gulir ke paling bawah fungsi `fetchFromGitHub(...)`. **Hapus baris `emptyList()`** yang masih tertinggal di bawah blok `finally { connection.disconnect() }` agar daftar `result` benar-benar dikembalikan ke UI:
   ```kotlin
               return@withContext result
           } finally {
               connection.disconnect()
           }
           // HAPUS baris `emptyList()` jika masih ada di sini!
       }
   ```

### 0.2 Cek `HomeScreen.kt` (Jika Masih Ada Sisa `Row` Sesi 2)
Buka `app/src/main/kotlin/com/gdgoc/luminawalls/ui/screens/home/HomeScreen.kt`. Jika di atas `LazyVerticalGrid` masih ada blok `Row` peninggalan Sesi 2 seperti di bawah ini, **hapus seluruh blok tersebut** agar tidak menumpuk di belakang grid:

```kotlin
// HAPUS blok sisa Sesi 2 ini jika masih ada di HomeScreen.kt:
if (wallpapers.isNotEmpty()) {
    Row(
        modifier = Modifier
            .fillMaxWidth()
            .padding(horizontal = 14.dp, vertical = 14.dp),
        horizontalArrangement = Arrangement.spacedBy(10.dp),
    ) {
        wallpapers.take(2).forEach { wallpaper ->
            WallpaperCard(
                wallpaper = wallpaper,
                onWallpaperClick = onWallpaperClick,
                modifier = Modifier.weight(1f),
            )
        }
    }
}

// Sisakan LazyVerticalGrid saja di bawah sini:
LazyVerticalGrid(
    columns = GridCells.Fixed(2),
    ...
)
```

*(Catatan: masalah foto profil instruktur dan avatar kontributor yang masih tertutup kotak abu-abu pada `NetworkImage.kt` akan ikut langsung beres pada **Langkah 4** di bawah nanti.)*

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
Cari komentar `TODO` di dalam `fetchWallpapersFromApi`, lalu tempel kode berikut (disarankan hapus `emptyList()` di bawahnya):

```kotlin
        // TODO: [Session 5] Eksekusi HTTP request ke BASE_URL via OkHttp dan deserialisasi JSON array ke List<Wallpaper> di bawah sini:
        return@withContext try {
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

### 4.1 Tambahkan Import Tambahan di Bagian Atas
Tambahkan import baru berikut di bagian atas `NetworkImage.kt` (jika dari Sesi 4 sudah ada `LocalContext`, `SubcomposeAsyncImage`, dan `ImageRequest`, tidak perlu ditulis ulang; hapus jika ada baris import yang dobel):

```kotlin
import android.graphics.drawable.BitmapDrawable
import coil.ImageLoader
import coil.request.SuccessResult
import com.gdgoc.luminawalls.data.repository.WallpaperRepository
```

*(Jika belum ada dari Sesi 4, pastikan tiga import Coil/Compose ini juga terpasang: `LocalContext`, `SubcomposeAsyncImage`, dan `ImageRequest`.)*

### 4.2 Lengkapi `ImageCacheManager`
1. Tepat di dalam `object ImageCacheManager {` (di atas `suspend fun loadImage`), tambahkan `customLoader` dan `getImageLoader` agar Coil memakai `WallpaperRepository.httpClient`:

```kotlin
    private var customLoader: ImageLoader? = null

    fun getImageLoader(context: Context): ImageLoader {
        return customLoader ?: synchronized(this) {
            customLoader ?: ImageLoader.Builder(context.applicationContext)
                .okHttpClient(WallpaperRepository.httpClient)
                .crossfade(true)
                .build().also { customLoader = it }
        }
    }
```

2. Cari komentar `TODO` di dalam `suspend fun loadImage(...)`, tempel kode berikut di bawahnya (lalu hapus baris `null` di paling bawah jika masih ada):

```kotlin
        // TODO: [Session 5] Aktifkan pemuatan Bitmap menggunakan Coil di bawah sini:
        if (url.isBlank()) return@withContext null
        return@withContext try {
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
```

### 4.3 Pasang `SubcomposeAsyncImage` di `NetworkImage`
Cari komentar `TODO` di dalam fungsi `NetworkImage(...)`. **Hapus seluruh isi lama di bawah komentar `TODO` tersebut**, lalu tempel kode berikut:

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

> **Penting (Sering Terlewat):** Scroll sampai **kurung tutup `}` paling bawah** fungsi `NetworkImage`. Jika di bawah `SubcomposeAsyncImage(...)` masih ada beberapa baris kosong lalu blok `Box` peninggalan Sesi 1/2 berikut, **hapus blok `Box` ini**:
>
> ```kotlin
>     Box(
>         modifier = modifier
>             .fillMaxSize()
>             .background(MaterialTheme.colorScheme.surfaceContainerHigh),
>     )
> ```
>
> Jika `Box` tersebut masih ada, gambar sebenarnya sudah ter-download tetapi **tertutup kotak abu-abu** (hanya judul dan bayangan bawah yang tampak).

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

## Langkah 6: Uji Coba Fitur Aplikasi di HP Fisik (Mode Debug)

Sebelum masuk ke tahap build release (R8 dan Keystore), kita jalankan dan tes dulu aplikasinya secara penuh di HP untuk memastikan semua fitur dari Sesi 1 sampai Sesi 5 berjalan normal:

1. Sambungkan HP Android ke laptop dengan **USB Debugging** aktif, lalu klik tombol **Run 'app'** di Android Studio.
2. **Cek Home Screen:** Pastikan katalog wallpaper online dari server Cloudflare Worker muncul dan gambar tampil mulus saat di-scroll.
3. **Cek Tab Contributors:** Pastikan daftar kontributor GitHub serta foto profil instruktur dan kontributor sudah tampil (bug Sesi 4 sudah beres).
4. **Cek Fitur Ganti Wallpaper:**
   - Ketuk salah satu wallpaper untuk masuk ke `PreviewScreen`.
   - Ketuk tombol **Terapkan Wallpaper**, lalu pilih **Layar Utama** atau **Layar Kunci**.
   - Tunggu indikator loading selesai, lalu tekan tombol Home di HP kamu untuk memastikan wallpaper benar-benar berubah.

Kalau seluruh fitur di atas sudah jalan lancar di HP, sekarang kita bungkus aplikasi ini menjadi APK rilis yang jauh lebih ringan.

---

## Langkah 7: Aktifkan R8 & Buat Keystore untuk Signed Release APK

Secara bawaan, `./gradlew assembleRelease` menghasilkan `app-release-unsigned.apk` yang **tidak bisa langsung di-install** di HP Android sebelum ditandatangani dengan **Keystore**. Di langkah ini kita membuat folder `keystore/` terlebih dahulu agar aman dari Git, lalu membuat key dan mengaktifkan R8.

### 7.1 Buat Folder `keystore` (Otomatis Ter-ignore Git)
Di file `.gitignore` proyek ini sudah terdaftar aturan `keystore/` dan `*.jks`, sehingga seluruh isi folder `keystore` otomatis diabaikan oleh Git dan aman saat `git push`. Buat foldernya dulu dengan salah satu cara berikut:

- **Lewat Android Studio**: di panel **Project** sebelah kiri, klik kanan folder root proyek (`MobileDev`) -> **New** -> **Directory** -> ketik **`keystore`** -> tekan **Enter**.
- **Lewat Terminal**: jalankan perintah `mkdir keystore` di root proyek `MobileDev`.

### 7.2 Buat File `keystore/release.jks` Sekali Tempel di Terminal
Buka tab **Terminal** di Android Studio (pastikan berada di folder root proyek `MobileDev`), lalu tempel satu baris perintah berikut dan tekan **Enter**:

```bash
keytool -genkeypair -v -keystore keystore/release.jks -keyalg RSA -keysize 2048 -validity 10000 -alias luminawalls -storepass luminawalls123 -keypass luminawalls123 -dname "CN=LuminaWalls, OU=GDGoC, O=Widyatama, L=Bandung, ST=Jawa Barat, C=ID"
```

Perintah ini langsung membuat berkas `keystore/release.jks` tanpa perlu mengisi banyak kolom dialog. Karena berada di dalam folder `keystore/`, file ini otomatis ter-ignore oleh Git dan tidak akan ikut ter-upload ke GitHub.

*(Jika lebih suka membuat file `.jks` lewat dialog klik-klik di Android Studio daripada perintah Terminal di atas, cukup aktifkan `isMinifyEnabled = true` dan `isShrinkResources = true` pada `app/build.gradle.kts` di **Langkah 7.3**, lalu ikuti lipatan **Alternatif: Jika ingin membuat Keystore lewat menu GUI Android Studio** di bagian bawah.)*

### 7.3 Aktifkan R8 & Pasang `signingConfigs` di `app/build.gradle.kts`
Buka berkas `app/build.gradle.kts`. Tepat di atas blok `buildTypes {`, tambahkan blok `signingConfigs`, lalu aktifkan `isMinifyEnabled = true`, `isShrinkResources = true`, dan `signingConfig` di dalam `release`:

```kotlin
    signingConfigs {
        create("release") {
            storeFile = rootProject.file("keystore/release.jks")
            storePassword = "luminawalls123"
            keyAlias = "luminawalls"
            keyPassword = "luminawalls123"
        }
    }

    buildTypes {
        debug {
            isMinifyEnabled = false
        }

        // TODO: [Session 5] Aktifkan optimasi R8 pada mode Release saat belajar rilis produksi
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

Klik **Sync Now** di pojok kanan atas jika Android Studio memintanya.

### 7.4 Build APK Release & Bandingkan Ukurannya
Jalankan perintah berikut di Terminal Android Studio:

```bash
./gradlew assembleRelease
```

*(Untuk pengguna Windows PowerShell/CMD yang memakai `./gradlew.bat`, jika `./gradlew` tidak jalan, gunakan `.\gradlew.bat assembleRelease`.)*

Setelah proses build selesai:
1. Buka berkas APK hasil build di `app/build/outputs/apk/release/app-release.apk`.
2. Bandingkan ukuran `app-debug.apk` (puluhan MB) dengan `app-release.apk` (turun drastis menjadi sekitar beberapa MB saja berkat R8).
3. Kirim dan install `app-release.apk` langsung ke HP Android kamu untuk memastikan aplikasi tetap berjalan normal.

<details>
<summary><strong>Alternatif: Jika ingin membuat Keystore lewat menu GUI Android Studio</strong></summary>

Pastikan kamu sudah membuat folder `keystore` dari **Langkah 7.1** dan mengaktifkan `isMinifyEnabled = true` serta `isShrinkResources = true` di `app/build.gradle.kts` (tanpa perlu menambahkan `signingConfigs` jika ingin build lewat dialog ini).

1. Di menu bar atas Android Studio, klik **Build** -> **Generate Signed App Bundle or APK...** *(klik ikon garis tiga `≡` di pojok kiri atas jika menu bar tersembunyi)*.
2. Pilih **APK**, lalu klik **Next**.
3. Pastikan **Module** terpilih `LuminaWalls.app`, lalu klik **Create new...** di bawah kolom *Key store path*.
4. Isi formulir *New Key Store* seperti contoh berikut:
   - **Key store path**: Klik ikon folder di kanan kolom, buka dan klik folder **`keystore/`** yang sudah kamu buat di root proyek (`.../MobileDev/keystore`), lalu ketik `release.jks` di kolom **`File name:`** bagian bawah *(file `.jks` memang belum ada sebelumnya karena baru akan dibuat saat klik **OK**)*. Cara cepat lainnya: ketik langsung path lengkapnya di kolom *Key store path* (misalnya `.../MobileDev/keystore/release.jks`). **Jangan membuat file `.jks` kosong secara manual** sebelum dialog ini (jika muncul error `Failed to load keystore: Tag number over 30 is not supported`, hapus file `.jks` kosong yang telanjur ada lalu klik **OK** lagi).
   - **Password** & **Confirm** (bagian atas, untuk file Keystore): isi `luminawalls123` pada kedua kolom.
   - **Alias**: isi `luminawalls` (nama identitas kunci di dalam file `.jks`).
   - **Password** & **Confirm** (bagian Key, di bawah Alias): samakan menjadi `luminawalls123` agar tidak lupa.
   - **Validity (years)**: biarkan `25` (masa berlaku sertifikat, minimal 25 tahun untuk syarat rilis Android).
5. Pada bagian **Certificate** (identitas pembuat aplikasi yang tertanam di APK), isi minimal **First and Last Name** (kolom lain opsional, namun disarankan diisi lengkap jika ingin terlihat rapi seperti contoh di tabel):

   | Kolom Certificate | Arti / Keterangan | Contoh Pengisian |
   | :--- | :--- | :--- |
   | **First and Last Name** | Nama lengkap pembuat aplikasi (wajib diisi) | `Dimas Dwi` *(isi nama kamu)* |
   | **Organizational Unit** | Nama divisi atau tim (opsional) | `Mobile Dev` |
   | **Organization** | Nama organisasi, komunitas, atau kampus (opsional) | `GDGoC Widyatama` |
   | **City or Locality** | Nama kota (opsional) | `Bandung` |
   | **State or Province** | Nama provinsi (opsional) | `Jawa Barat` |
   | **Country Code (XX)** | Kode negara 2 huruf (opsional) | `ID` |

6. Klik **OK** untuk membuat dan menyimpan file Keystore.
7. Kamu akan kembali ke jendela awal dengan kolom **Key store path**, **Key store password**, **Key alias**, dan **Key password** sudah terisi otomatis. Centang **Remember passwords** agar tidak perlu mengetik ulang di build berikutnya, lalu klik **Next**.
8. Di jendela terakhir sebelum build dimulai:
   - **Destination Folder**: biarkan default (`.../MobileDev/app`), nantinya APK hasil build otomatis masuk ke subfolder `release/app-release.apk`.
   - **Build Variants**: klik hingga tersorot pada **`release`** *(jangan pilih `debug` agar optimasi R8 aktif)*. Begitu **`release`** dipilih, kolom **Selected App ID** di bawah **Selected Key** akan terisi otomatis.
   - Klik **Create** untuk memulai proses build APK rilis.
9. Setelah build selesai, klik tautan **locate** pada notifikasi di pojok kanan bawah Android Studio untuk membuka folder `app/release/` yang berisi `app-release.apk`.

</details>

> **Penting:** Jangan pernah meng-upload file `.jks` ke repositori GitHub publik.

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
