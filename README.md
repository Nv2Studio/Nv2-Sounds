# NV2 Sounds
<img width="1920" height="1080" alt="NV2 Sounds" src="images/nv2-sounds.jpg" />

A car sound workshop for Leonida. Put subwoofers and LED lights in your own car, place every part yourself and hear the bass, inside and outside.

Free mod for GTA 6 story mode on PC, by Nv2Days. Game version 1.0.2.1 only.

**[English](#supported-mod-loaders) | [Türkçe](#türkçe)**

## Supported mod loaders

| Mod loader | Supported | Download | How to install |
|---|---|---|---|
| **ViceHook** (VODKA, without VISE) | ✅ Yes | [⬇ Releases](https://github.com/Nv2Studio/Nv2-Sounds/releases) | [ViceHook](#vicehook) |
| **VISE** 1.2.5 or newer | ✅ Yes | [⬇ Releases](https://github.com/Nv2Studio/Nv2-Sounds/releases) | [VISE](#vise) |

Each mod loader has its own release and its own version number. On the releases page, choose the newest one with the name of your mod loader and take the `NV2.Sounds...zip` file, not "Source code". Install only one of the two.

## Features
- Four sound categories, $500 to $7,500, bought once for each car. An upgrade costs only the difference.
- Subwoofers with moving cones that make the open boot lid shake, many of them with lights: 30 in the ViceHook version, 18 in the VISE version.
- Motorized systems, ViceHook version only: FLIP, RAISE, RISE, WINGS and SPIN open by themselves a second after you open the boot, and shut with it.
- Ten lights, seven amplifiers and equalizers.
- 11 colours with rainbow: steady, blinking or with the bass.
- Turn a part with the mouse before you buy it, then place it, turn it and resize it yourself. Change or remove it later in MY CAR.
- Set the bass strength with B on the radio page of the vehicle menu.
- Park with the music on and people react: some like it, some complain, some film it and, rarely, friends come over to dance.

<img width="1280" height="720" alt="NV2 Sounds Katalog 1" src="https://github.com/user-attachments/assets/d0429904-3476-4437-9147-9e7985f40b6d" />
<img width="1280" height="720" alt="NV2 Sounds Katalog 2" src="https://github.com/user-attachments/assets/c5935840-b2cb-4b83-b5e0-964d7e5a652a" />
<img width="1280" height="720" alt="NV2 Sounds Katalog 3" src="https://github.com/user-attachments/assets/2281a63a-0288-44fe-aac8-b134402104cc" />
<img width="1280" height="720" alt="NV2 Sounds Katalog 4" src="https://github.com/user-attachments/assets/a99a6638-3d4b-4d74-b735-9c0c924bad0a" />
<img width="1280" height="720" alt="NV2 Sounds Katalog 5" src="https://github.com/user-attachments/assets/5933a558-c659-402f-9961-3e5455b0bced" />





---

## ViceHook

<img width="1920" height="1080" alt="NV2 Sounds 1 3 0 Katalog 1" src="https://github.com/user-attachments/assets/535f358a-d07b-4968-8b0c-b01cef97ffc1" />
<img width="1920" height="1080" alt="NV2 Sounds 1 3 0 Katalog 2" src="https://github.com/user-attachments/assets/2d4b9d33-7bd1-440f-9dc4-22053730afd0" />
<img width="1920" height="1080" alt="NV2 Sounds 1 3 0 Katalog 3" src="https://github.com/user-attachments/assets/ef175e48-ae79-4cc4-b562-02ad19d63fe1" />


For VODKA with ViceHook, without VISE. **[⬇ Download](https://github.com/Nv2Studio/Nv2-Sounds/releases)**

### Install
1. Close the game.
2. Download the ViceHook version from the releases page. Copy everything inside its `mods` folder into the `mods` folder of your VODKA port. Say yes to merging folders.
3. If a newer `ViceHook.dll` or `vicerpf_mods.dll` is already there, keep yours.
4. Start the game and follow the loudspeaker icon on the map to the NV2 SOUNDS sign (Compass Marine).
5. Stop at the red shutter in a car, sound the horn and drive in. Press K.

### Requirements
- Game version 1.0.2.1, story mode
- Tested only with VODKA
- A keyboard for the workshop

### Update from an older version
1. Close the game.
2. Copy everything inside the `mods` folder of the zip into your own `mods` folder and overwrite.
3. Use the new `vicerpf_mods.dll` from the zip, unless yours is newer.
4. Keep `mods\SoundSystem.txt`: your parts are in it.

### Speakers show "MODEL FILES NOT LOADED", or a plain mark on the map?
Copy the whole `loose` folder again and use the `vicerpf_mods.dll` from the zip, unless yours is newer.

### Remove
1. Close the game and delete `NV2Sounds.asi` and the folder `mods\loose\NV2SoundSystem`.
2. Delete `ViceHook.dll` and `vicerpf_mods.dll` only if no other mod needs them.

---

## VISE
<img width="1920" height="1080" alt="NV2 Sounds VISE" src="images/nv2-sounds-vise.jpg" />
<img width="1920" height="1080" alt="NV2 Sounds on the map" src="images/nv2-sounds-map-vise.jpg" />

Only for [VISE (VI Script Extender)](https://github.com/letilav0/VISE) 1.2.5 or newer. **[⬇ Download](https://github.com/Nv2Studio/Nv2-Sounds/releases)**

### Install
1. Close the game
2. Coming from the ViceHook version: first move `mods\NV2Sounds.asi`, `mods\ViceHook.dll`, `mods\vicerpf_mods.dll` and `mods\loose\NV2SoundSystem` out of the game's `mods` folder. Two `ViceHook.dll` files at once can crash the game. Keep `mods\SoundSystem.txt`: your parts are in it.
3. Copy the folders `mods` and `plugins` of the zip into the folder that holds `vodka.exe` (or your runner) and `vise.ini`. Say yes to merging folders.
4. `vise.ini` must say `enable_overlay = true`.
5. Start the game and drive to the NV2 SOUNDS sign (Compass Marine). Stop at the red shutter, sound the horn, drive in and press K.

### Requirements
- VISE 1.2.5 or newer
- Game version 1.0.2.1, story mode
- A keyboard for the workshop

### Update from an older VISE version
1. Close the game.
2. Copy the folders `mods` and `plugins` of the zip over the old ones and overwrite. Your parts stay.

### Something wrong?
Tell us on [Discord](https://discord.gg/MtMuwZWtR) and add the file `vise.log` (beside `vodka.exe`).

### Remove
Close the game and delete `plugins\NV2Sounds.asi` and the folder `mods\stream\NV2SoundSystem`.

---

## Good to know
- The bass is strong. Start with a low volume, above all with headphones.
- Your parts belong to the car model and its plate. They are kept in `mods\SoundSystem.txt`: keep that file, also when you update.
- Do not use it together with another mod that brings its own `am_ld_icons.ztyp`.
- No game files are changed. Back up your save before using mods.

## Permissions
- Do not re-upload or share this mod anywhere, changed or unchanged. Only Nv2Days may share it.
- Videos and streams are free to use it.
- NV2 Sounds is not part of VISE. VISE, ViceHook, vicerpf_mods, MinHook and the fonts belong to their authors. The licenses of what a package contains are in its zip.

Help and news: https://discord.gg/MtMuwZWtR

---

# Türkçe

Leonida için bir araba ses sistemi atölyesi. Kendi arabana subwoofer ve LED tak, her parçayı kendin yerleştir, bası içeride de dışarıda da duy.

GTA 6 hikâye modu için ücretsiz PC modu, yapan Nv2Days. Sadece oyunun 1.0.2.1 sürümünde çalışır.

## Desteklenen mod yükleyiciler

| Mod yükleyici | Destek | İndir | Kurulum |
|---|---|---|---|
| **ViceHook** (VODKA, VISE olmadan) | ✅ Var | [⬇ Releases](https://github.com/Nv2Studio/Nv2-Sounds/releases) | [ViceHook](#vicehook-türkçe) |
| **VISE** 1.2.5 ya da daha yeni | ✅ Var | [⬇ Releases](https://github.com/Nv2Studio/Nv2-Sounds/releases) | [VISE](#vise-türkçe) |

Her mod yükleyicinin kendi release'i ve kendi sürüm numarası var. Releases sayfasında, kullandığın mod yükleyicinin adı yazan en yeni sürümü seç. "Source code" değil, `NV2.Sounds...zip` dosyasını indir. İkisinden yalnızca birini kur.

## Özellikler
- $500 ile $7.500 arasında, araba başına bir kez alınan dört ses kategorisi. Yükseltirken yalnızca aradaki farkı ödersin.
- Konileri oynayan ve açık bagaj kapağını titreten, birçoğu ışıklı subwoofer'lar: ViceHook sürümünde 30, VISE sürümünde 18 tane.
- Motorlu sistemler, yalnızca ViceHook sürümünde: FLIP, RAISE, RISE, WINGS ve SPIN, bagajı açtıktan bir saniye sonra kendiliğinden açılır, bagajla birlikte kapanır.
- On ışık, yedi amfi ve ekolayzer.
- Rainbow dahil 11 renk: sabit, yanıp sönen ya da basla birlikte.
- Parçayı almadan önce mouse ile çevir, sonra yerini, yönünü ve boyutunu kendin ayarla. MY CAR'dan sonradan düzenle ya da çıkar.
- Araç menüsünün radyo sayfasında B ile basın gücünü ayarla.
- Müzik açıkken park et, insanlar tepki versin: kimi beğenir, kimi söylenir, kimi telefonla çeker, nadiren de arkadaşlar gelip dans eder.

---

## ViceHook (Türkçe)

ViceHook ile çalışan VODKA için, VISE olmadan. **[⬇ İndir](https://github.com/Nv2Studio/Nv2-Sounds/releases)**

### Kurulum
1. Oyunu kapat.
2. Releases sayfasından ViceHook sürümünü indir. İçindeki `mods` klasöründe ne varsa VODKA portunun `mods` klasörüne kopyala. Klasörler birleştirilsin mi diye sorarsa evet de.
3. Orada daha yeni bir `ViceHook.dll` ya da `vicerpf_mods.dll` varsa kendininkini koru.
4. Oyunu aç, haritadaki hoparlör simgesini takip ederek NV2 SOUNDS tabelasına git (Compass Marine).
5. Arabayla kırmızı kepengin önünde dur, korna çal ve içeri gir. K'ye bas.

### Gereksinimler
- Oyunun 1.0.2.1 sürümü, hikâye modu
- Yalnızca VODKA ile denendi
- Atölye için klavye

### Eski sürümden güncelleme
1. Oyunu kapat.
2. Zip'teki `mods` klasörünün içindekileri kendi `mods` klasörüne kopyala, üzerine yazmaya evet de.
3. Seninki daha yeni değilse zip'teki yeni `vicerpf_mods.dll` dosyasını kullan.
4. `mods\SoundSystem.txt` kalsın: parçaların orada.

### Hoparlörlerde "MODEL FILES NOT LOADED" mı yazıyor, haritada düz bir işaret mi var?
`loose` klasörünün tamamını yeniden kopyala ve seninki daha yeni değilse zip'teki `vicerpf_mods.dll` dosyasını kullan.

### Kaldırma
1. Oyunu kapat, `NV2Sounds.asi` dosyasını ve `mods\loose\NV2SoundSystem` klasörünü sil.
2. `ViceHook.dll` ve `vicerpf_mods.dll` dosyalarını yalnızca başka bir mod kullanmıyorsa sil.

---

## VISE (Türkçe)

Yalnızca [VISE (VI Script Extender)](https://github.com/letilav0/VISE) 1.2.5 ya da daha yenisi için. **[⬇ İndir](https://github.com/Nv2Studio/Nv2-Sounds/releases)**

### Kurulum
1. Oyunu kapat.
2. ViceHook sürümünden geçiyorsan önce `mods\NV2Sounds.asi`, `mods\ViceHook.dll`, `mods\vicerpf_mods.dll` ve `mods\loose\NV2SoundSystem`'i oyunun `mods` klasöründen başka yere taşı. İki `ViceHook.dll` aynı anda oyunu çökertebilir. `mods\SoundSystem.txt` kalsın: parçaların orada.
3. Zip'teki `mods` ve `plugins` klasörlerini `vodka.exe` (ya da kullandığın başlatıcı) ile `vise.ini`'nin olduğu klasöre kopyala. Klasörler birleştirilsin mi diye sorarsa evet de.
4. `vise.ini` içinde `enable_overlay = true` yazmalı.
5. Oyunu aç, NV2 SOUNDS tabelasına git (Compass Marine). Kırmızı kepengin önünde dur, korna çal, içeri gir ve K'ye bas.

### Gereksinimler
- VISE 1.2.5 ya da daha yeni
- Oyunun 1.0.2.1 sürümü, hikâye modu
- Atölye için klavye

### Eski VISE sürümünden güncelleme
1. Oyunu kapat.
2. Zip'teki `mods` ve `plugins` klasörlerini eskilerin üstüne kopyala, üzerine yazmaya evet de. Parçaların kalır.

### Sorun mu var?
[Discord](https://discord.gg/MtMuwZWtR)'da yaz ve `vise.log` dosyasını ekle (`vodka.exe`'nin yanında).

### Kaldırma
Oyunu kapat, `plugins\NV2Sounds.asi` dosyasını ve `mods\stream\NV2SoundSystem` klasörünü sil.

---

## Bilmen gerekenler
- Bas güçlüdür. Özellikle kulaklıkla, düşük sesle başla.
- Parçalar arabanın modeline ve plakasına bağlıdır. `mods\SoundSystem.txt` dosyasında tutulur; güncellerken de bu dosyayı sakla.
- Kendi `am_ld_icons.ztyp` dosyasını getiren başka bir modla birlikte kullanma.
- Hiçbir oyun dosyası değişmez. Mod kullanmadan önce kaydını yedekle.

## İzinler
- Bu modu, değiştirilmiş olsun ya da olmasın, hiçbir yerde yeniden yükleme veya paylaşma. Yalnızca Nv2Days paylaşabilir.
- Videolarda ve yayınlarda kullanmak serbesttir.
- NV2 Sounds, VISE'ın bir parçası değildir. VISE, ViceHook, vicerpf_mods, MinHook ve yazı tipleri kendi yapımcılarına aittir. Her paketin içindekilerin lisansları kendi zip'indedir.

Yardım ve haberler: https://discord.gg/MtMuwZWtR

<img width="1920" height="1080" alt="NV2 Sounds 2" src="https://github.com/user-attachments/assets/e9e729e4-3f96-4dd9-af43-6b876ad2ef05" />
<img width="1920" height="1080" alt="NV2 Sounds 4" src="https://github.com/user-attachments/assets/6beaf60f-6482-4f8f-981e-280236242342" />
<img width="1920" height="1080" alt="NV2 Sounds 3" src="https://github.com/user-attachments/assets/419e399d-303e-4b0e-8df3-a3fa03f6f713" />
