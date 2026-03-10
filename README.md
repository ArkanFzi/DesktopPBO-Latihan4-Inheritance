# PBO-Latihan4-Inheritance

Repositori ini berisi latihan keempat dalam pembelajaran **Pemrograman Berorientasi Objek (PBO)** menggunakan C#. Materi berfokus pada salah satu pilar utama OOP, yaitu **Inheritance (Pewarisan)**.

## 📖 Tentang

Latihan ini mengimplementasikan konsep pewarisan dengan studi kasus kendaraan — `Vehicle` sebagai parent class dan `Car` sebagai child class yang mewarisi properti dan method dari parent-nya.

## 🛠️ Teknologi

- **Bahasa**: C#
- **Framework**: .NET (Console Application)
- **IDE**: Visual Studio

## 📁 Struktur Folder

```
pertemuan_4/
├── Vehicle.cs          # Parent class (base class)
├── Car.cs              # Child class (derived class)
├── Program.cs          # Entry point / main program
└── pertemuan_4.csproj
```

## 📚 Topik yang Dipelajari

- ✅ **Inheritance**: Class `Car` mewarisi `Vehicle`
- ✅ **Parent class** (`Vehicle`): field `brand`, method `honk()`
- ✅ **Child class** (`Car`): field `modelName` (properti tambahan)
- ✅ Pembuatan objek dari class turunan: `new Car()`
- ✅ Akses ke field dan method yang diwarisi dari parent
- ✅ Namespace di C#

## 🏗️ Struktur Class

```
Vehicle
├── field: brand (string)
└── method: honk()
    └── Car (turunan dari Vehicle)
        └── field: modelName (string)
```

## 🚀 Cara Menjalankan

1. Buka folder ini dengan **Visual Studio** atau **dotnet CLI**
2. Jalankan: `dotnet run`
