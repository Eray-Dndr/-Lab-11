# Profiles App

Profiles App, React Native ve Expo kullanarak geliştirdiğim bir mobil uygulamadır. Uygulama, bir API üzerinden profil verilerini alarak liste halinde görüntüler. Kullanıcı herhangi bir profile dokunduğunda detay sayfasına yönlendirilir ve seçilen profile ait bilgiler görüntülenir.

## Özellikler

* API üzerinden profil verilerini çekme
* Profil listesini görüntüleme
* Profil detay sayfası
* Sayfalar arası navigasyon
* Sayfalama (Pagination)
* Pull to Refresh desteği
* Yüklenme göstergesi
* Hata yönetimi ve tekrar deneme seçeneği

## Kullanılan Teknolojiler

* React Native
* Expo
* React Navigation
* Axios
* JavaScript

## Proje Yapısı

```text
profiles-app
│
├── api/
│   └── client.js
│
├── screens/
│   ├── ProfilesListScreen.js
│   └── ProfileDetailScreen.js
│
├── App.js
├── index.js
├── package.json
└── app.json
```

## Kurulum

Projeyi klonladıktan sonra aşağıdaki komutları çalıştırabilirsiniz.

```bash
npm install
npx expo start
```

Uygulamayı Expo Go veya Android Emulator üzerinden çalıştırabilirsiniz.

## Kullandığım Yapılar

* React Functional Components
* `useState`
* `useEffect`
* Axios ile API istekleri
* React Navigation (Native Stack)
* `FlatList`
* `Pressable`
* `ActivityIndicator`
* `RefreshControl`
* Sayfalama (Pagination)
* Hata ve yüklenme durumu yönetimi
