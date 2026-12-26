# Öğrenci ve Ders Yönetimi

**C# Windows Forms ile öğrenci ve ders kayıtlarını yöneten, ağırlıklı notu ve başarı durumunu hesaplayan masaüstü uygulaması.**

Bir öğrenciyi seçtiğinizde dersleri ve başarı bilgileri aynı tabloda görünür. Öğrenci numarası ve ders kodu kontrolleri tekrarlı kayıtları önler.

## Örnek kullanım

Vizesi 40, finali 60 olan bir ders ekleyin. Vizenin %40 ve finalin %60 ağırlığıyla ortalama 52 olur. Geçme sınırı 50 olduğu için ders başarılı görünmelidir. Kayıtlar oturum süresince saklanır.

## Çalıştırma

Windows’ta Visual Studio ile `SSProject.sln` dosyasını açın. .NET masaüstü geliştirme bileşenini yükleyip F5 ile başlatın.

<details>
<summary>Teknik ayrıntılar ve kurulum notları</summary>

## Features

- Add students with unique student numbers
- Add courses with course name, code, credit, midterm, and final grades
- Weighted grade calculation: 40% midterm and 60% final
- Pass/fail status at a 50-point threshold
- List the selected student's courses in a data grid
- Basic validation for required fields, credit value, duplicate student IDs, and duplicate course codes

## Run locally

1. Open `SSProject.sln` in Visual Studio on Windows.
2. Install the **.NET desktop development** workload when prompted.
3. Build and run the application.

## Technical notes

- UI: Windows Forms
- Architecture: simple controller and model layers
- Data is kept in memory for the current application session.

</details>
