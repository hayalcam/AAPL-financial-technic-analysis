# AAPL-financial-technic-analysis
Automated Technical Analysis &amp; Decision Support System in Python: Computes 52 indicators from Yahoo Finance, generates 44 charts, and exports comprehensive PDF &amp; Excel reports.
# 📈 Otomatik Teknik Analiz ve Karar Destek Sistemi
Yahoo Finance (`yfinance`) üzerinden tarihsel fiyat verilerini çekerek **52 teknik göstergeyi** hesaplayan, çok faktörlü bir puanlama modeliyle alım-satım kararları üreten ve sonuçları **44 grafikli PDF** ile **13 sekmeli Excel** raporuna dönüştüren Python uygulamasıdır.

## 🚀 Özellikler

* **Veri Çekme:** Seçilen hisse senedi için halka arzdan günümüze tüm günlük OHLCV verilerini otomatik indirir.
* **52 Teknik Gösterge ve İstatistik:** Trend (SMA, EMA, WMA, MACD, ADX), Momentum (RSI, Stokastik, CCI, ROC), Volatilite (ATR, Bollinger Bantları), Hacim (OBV, CMF, MFI, VROC, A/D) ve Risk metrikleri (Sharpe, Sortino, Calmar, VaR %95, CVaR %95, Drawdown).
* **Puanlama ve Karar Motoru:** Göstergeleri ağırlıklı olarak (Trend %35, Momentum %30, Hacim %25, Volatilite %10) puanlayarak `0–100` arası Teknik Skor üretir; ATR tabanlı Stop Loss ve 1R/2R/3R kâr al hedeflerini hesaplar.
* **Görselleştirme ve Raporlama:** 
  * `44 adet` yüksek çözünürlüklü teknik analiz grafiği (`PNG`)
  * `68 sayfalık` Türkçe karakter destekli yönetici ve teknik analiz raporu (`PDF`)
  * `13 sekmeli` ve tüm grafikleri gömülü olarak içeren çalışma kitabı (`XLSX`)

## 🛠️ Kurulum ve Kullanım

1. Gerekli kütüphaneleri yükleyin:
   ```bash
   pip install yfinance pandas numpy matplotlib fpdf2 openpyxl Pillow
Kodun başındaki hisse bilgilerini düzenleyin:

Python
TICKER = "AAPL"          # Örn: "MSFT", "NVDA", "THYAO.IS"
COMPANY_NAME = "Apple Inc."
Kodu Google Colab veya yerel Python ortamınızda çalıştırın. İşlem tamamlandığında TICKER_Teknik_Analiz_Raporu.pdf ve TICKER_Teknik_Analiz_Raporu.xlsx dosyaları otomatik olarak oluşturulacaktır.

⚠️ Yasal Uyarı
Bu proje yalnızca eğitim ve karar destek amaçlı deneysel bir modeldir; yatırım tavsiyesi niteliği taşımaz.
