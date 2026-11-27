# STM32CubeIDE hedef projesi kurulumu

## Mevcut durum

`cubemx/FireAlarmDemo.ioc`, STM32F401RE için ADC1, TIM2, USART2, temel GPIO ve HSI saat ayarlarını içeren bir CubeMX yapılandırma başlangıç dosyasıdır. Bu dosya bu ortamda STM32CubeMX ile açılıp kaydedilmedi; bu nedenle doğrulanmış, kod üretmiş bir CubeIDE projesi olarak değerlendirilmemelidir.

STM32CubeIDE/CubeMX ve STM32CubeF4 paketi bu çalışma ortamında kurulu değil. Bu yüzden `.project`, `.cproject`, HAL/CMSIS, startup ve linker dosyalarını CubeMX tarafından üretmek ve hedef derlemesi almak mümkün olmadı. CubeMX `.ioc` dosyasını ayarları saklamak ve yapılandırmaya göre proje/kod üretmek için kullanır; yalnızca `.ioc` dosyasının depoda bulunması derlenebilir proje sağlamaz. Bkz. [ST STM32CubeMX kullanıcı kılavuzu](https://dev.st.com/stm32cube-docs/stm32cubemx/6.19.0/en/docs/markup/CubeMX_UserManual/chapters/02_2_getting_started_with_stm32cubemx.html).

## CubeIDE'de yapılandırmayı üretme

1. STM32CubeIDE'de `cubemx/FireAlarmDemo.ioc` dosyasını açın. Gerekirse STM32CubeF4 firmware paketini indirip kurun.
2. CubeMX sürümünüz dosyayı yükseltmek isterse önce bir kopya alın, sonra migration ile açın.
3. Pinout ve Clock Configuration ekranlarında bu belgedeki ayarları denetleyin. Seçilen saat ayarı HSI 16 MHz, PLL kapalı, AHB/APB1/APB2 bölücüsü 1 olmalıdır.
4. Project Manager'da STM32CubeIDE toolchain seçili olmalı; kodu repo kökünün dışında yeni bir klasöre üretin. Böylece mevcut masaüstü demo dosyaları ve HAL taslağı üzerine yazılmaz.
5. Oluşan CubeIDE proje kabuğuna uygulama dosyalarını taşıyıp birleştirin. Mevcut `Core/Src/main.c` HAL başlangıç ve `main()` girişini içerir; CubeMX'in ürettiği `main.c`, GPIO/ADC/UART/TIM/MSP ve kesme dosyalarıyla aynı isimli bölümleri körlemesine kopyalamayın. Tek bir tanım kalacak biçimde birleştirin.
6. `FIRE_ALARM_SIMULATION` değerini `0` yaparak gerçek ADC okuma yolunu seçin. Sensör eşiklerini ve PC13 bağlantı polaritesini sensör/kart bilgileriyle doğrulayın.
7. Projeyi STM32CubeIDE'de derleyin. Kart bulunmadığından bu depoda yükleme, UART, LED/buzzer, buton ve sensör davranışı test edilmedi.

## Taslak çevre birimi değerleri

| Birim | Taslak ayar |
|---|---|
| MCU/kart | STM32F401RE / NUCLEO-F401RE varsayımı |
| Saat | HSI 16 MHz, PLL kapalı; AHB/APB1/APB2 = 16 MHz |
| ADC1 | 12 bit, scan açık, iki rank: PA0/IN0 sonra PA1/IN1, 84 çevrim |
| TIM2 | İç saat, prescaler 15999, period 999, update kesmesi açık; 16 MHz timer saati varsayımıyla 1 Hz |
| USART2 | PA2 TX / PA3 RX, 115200 baud, 8 data bit, parity yok, 1 stop bit |
| LED/buzzer sürücü | PA5 ve PB0 push-pull çıkış |
| Buton | PC13 input, pull-down; yazılımda basılı seviye yüksek varsayılmıştır |

Eşikler hâlâ örnek ham ADC değerleridir (duman 2600, sıcaklık 2400). Sensör modeli ve analog ön uç belli olmadan fiziksel birimlere çevrilemez veya güvenlik eşiği kabul edilemez. PB0 doğrudan buzzer yükünü sürmek için kullanılmamalı; uygun transistor/sürücü devresi kurulmalıdır.
