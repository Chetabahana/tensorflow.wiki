==Skema==

* [[Machine Learning Buat yang Ngerasa Bodo|https://piyut-dyoni.medium.com/machine-learning-buat-yang-ngerasa-bodo-e37bc5b26d9d]]

[[<img src=https://user-images.githubusercontent.com/36441664/122640446-d9a0f200-d129-11eb-8916-5f83d525e06b.png>|https://www.quora.com/What-is-the-most-efficient-way-to-learn-TensorFlow]]

[[Brainware#skema|<img src=https://user-images.githubusercontent.com/36441664/123180335-4cf18d80-d4b5-11eb-8df8-c1c16b2be76a.jpg>]]

===Pola===

* [[Make an exFAT Bootable USB Flash Drive|https://www.pendrivelinux.com/make-an-exfat-bootable-usb-flash-drive/]]
* [[Make USB Bootable from Windows|https://www.pendrivelinux.com/category/new-usb-linux-tutorials/]]

[[https://user-images.githubusercontent.com/36441664/123180341-4fec7e00-d4b5-11eb-8320-adf3aeb1b093.png]]
[[https://user-images.githubusercontent.com/36441664/123180342-50851480-d4b5-11eb-803c-680746ebb902.png]]

====Basis====

* [[USB BIOS Boot Options|https://www.pendrivelinux.com/category/bios-usb-boot-options/]]
* [[Create Bootable USB with Live CD|https://www.pendrivelinux.com/category/usb-installs-from-linux/]]

[[https://user-images.githubusercontent.com/36441664/123180346-511dab00-d4b5-11eb-8020-96b388b6b357.png]]
[[https://user-images.githubusercontent.com/36441664/125730716-0f8a0292-5496-4848-b124-8cff795888ec.png]]
[[<img src=https://user-images.githubusercontent.com/36441664/126021489-9c2ea2b6-6ff0-4e0a-acfe-0e2ea1cfc51c.png>|https://github.com/chetabahana/MSDOS]]
====Frame====

* [[Bootsect Command-Line Options|https://docs.microsoft.com/en-us/previous-versions/windows/it-pro/windows-vista/cc749177(v=ws.10)?]]
* [[How To: Check if My USB Flash Drive is Bootable?|https://www.getusb.info/how-to-check-if-my-usb-flash-drive-is-bootable/]]

[[https://user-images.githubusercontent.com/36441664/122685645-f119d100-d236-11eb-8a8d-f6febc829df6.png]]
[[https://user-images.githubusercontent.com/36441664/123183813-90032f00-d4bc-11eb-8419-22ed4fb182f6.png]]
[[https://user-images.githubusercontent.com/36441664/123187877-33f0d880-d4c5-11eb-9556-6ab79f69dc45.png]]

===Form===

* [[Rufus Downloads|http://rufus.ie/downloads/]]
* [[How to create a floppy boot disk in Windows|https://www.bleepingcomputer.com/tutorials/create-floppy-boot-disk-in-windows/]]

[[https://user-images.githubusercontent.com/36441664/123233496-4fc79f00-d504-11eb-85ae-6869a2991f5b.png]]
[[https://user-images.githubusercontent.com/36441664/123179408-8a551b80-d4b3-11eb-9396-9f328ac69fb4.jpg]]

====Shape====

* [[GOTEK wireless floppy emulator preview|https://github.com/chetabahana/floppy/tree/Chetabahana/src/gotek/manual]]
* [[Gotek drive - Flash Floppy custom firmware install (Youtube)|https://www.youtube.com/watch?v=-K31S2xqZIk&t=16m09s]]

[[https://user-images.githubusercontent.com/36441664/123180870-57f8ed80-d4b6-11eb-89e1-cf8786d0dc14.jpg]]
[[https://user-images.githubusercontent.com/36441664/123179535-cd16f380-d4b3-11eb-95c3-0a5b7ef21ad4.jpg]]
[[https://user-images.githubusercontent.com/36441664/123187010-84ffcd00-d4c3-11eb-8aad-6c40553b752b.png]]

====Profile====

* [[Make a Bootable USB drive|https://thesystemmaster.com/usb_bootable.php]]
* [[Add a Boot Menu to a Bootable USB|https://thesystemmaster.com/usb_dos_menu.php]]

> Diskpart
```DOS
list disk
sel disk 3
clean
convert mbr
list disk
cre par pri
shrink minimum=50
format fs=exfat label=HOSTUSB quick
cre par pri
format fs=fat32 label=BOOT quick
assign
list par
list vol
exit
```

$ Command
```DOS
cd %UserProfile%\Desktop\grub
grub-install.exe --force --no-floppy --target=i386-pc --boot-directory=J:\boot //./PHYSICALDRIVE3
grub-install.exe --force --removable --no-floppy --target=x86_64-efi --boot-directory=J:\boot --efi-directory=J:\
grub-install.exe --force --removable --no-floppy --target=i386-efi --boot-directory=J:\boot --efi-directory=J:\
```

[[https://user-images.githubusercontent.com/36441664/123399523-e6609280-d5ce-11eb-9d2a-a3c361c2a624.png]]
[[https://user-images.githubusercontent.com/36441664/123529795-25512e00-d71e-11eb-81ce-e558383da9c9.png]]

===Node===

* [[Boot Disk – Guide for Windows XP, Vista, 7, 8, 8.1, 10|https://neosmart.net/wiki/boot-disk/]]
* [[Windows XP Professional X64 edition (Pre activated)|https://archive.org/details/WindowsXPProfessional64BitCorporateEdition]]

[[https://user-images.githubusercontent.com/36441664/123492988-4a25a280-d645-11eb-9660-0bd4a1feefe9.png]]
[[https://user-images.githubusercontent.com/36441664/123529791-22563d80-d71e-11eb-9bb7-72cdf8960fbf.png]]

====Theory====

* [[Windows 7 Ultimate SP 1 Full Activated(x 86x 64)|https://archive.org/details/Windows7UltimateSP1FullActivatedx86x64Mshaz1000]]
* [[Windows 7 Professional SP1 (32/64 bit (virtual machines)|https://archive.org/details/windows-7-professional-with-sp1-x64-dvd-iso]]

[[https://user-images.githubusercontent.com/36441664/123529868-e4a5e480-d71e-11eb-9bec-8cc050f39781.png]]
[[https://user-images.githubusercontent.com/36441664/123529793-24200100-d71e-11eb-8129-adec54076d53.png]]
[[https://user-images.githubusercontent.com/36441664/123529794-24b89780-d71e-11eb-8e7f-50023b87ef13.png]]

====Outline====

* [[USB Boot Linux from a Flash Drive|https://www.pendrivelinux.com/]]
* [[How to make WSL run services at startup|https://superuser.com/questions/1343558/how-to-make-wsl-run-services-at-startup]]

[[https://user-images.githubusercontent.com/36441664/123407435-2c6d2480-d5d6-11eb-8b5a-82694d1193b9.png]]
[[https://user-images.githubusercontent.com/36441664/123399437-cfba3b80-d5ce-11eb-9890-21130c5e7164.png]]

[[<img src=https://user-images.githubusercontent.com/36441664/123406728-67bb2380-d5d5-11eb-8840-8d8170ab10de.png>|https://github.com/chetabahana/Ventoy/wiki]]

Namun yang sulit itu sebenernya ide nya, segala bahasa atau mesin serumit apapun kita bisa pelajari. Tapi ide jitu dan benar mau dapat darimana?

==Konsep==

* [[Windows and Containers|https://docs.microsoft.com/en-us/virtualization/windowscontainers/about/]]
* [[Portable App Directory|https://portableapps.com/apps]]

Dengan cara konfigurasi ini maka segala keterbatasan yang ada di komputer kita memjadi terbuka lebar. Kita dapat kembangkan ide dengan bahasa dan mesin jenis apapun.

<br>[[<img src=https://user-images.githubusercontent.com/36441664/123531943-d5c92d00-d732-11eb-817a-6a910a7733d3.png>|https://docs.microsoft.com/en-us/virtualization/windowscontainers/about/]]
[[Docker-Builds#Skema|<img src=https://chetabahana.github.io/images/docker/orchestra.png>]]

[[https://user-images.githubusercontent.com/36441664/121990359-d921f780-cdc7-11eb-9983-3070194b6be5.png]]

[[https://user-images.githubusercontent.com/36441664/84532586-b2daff00-ad10-11ea-9880-ff7e97858cd3.gif]]

===Logics===

* [[GUI Format FAT32 oleh Ridgecrop Consultants|http://ridgecrop.co.uk/index.htm?guiformat.htm]]
* [[Cara Memformat Drive USB Lebih Besar Dari 32GB Dengan FAT32 di Windows|https://id.if-koubou.com/articles/how-to/how-to-format-usb-drives-larger-than-32gb-with-fat32-on-windows.html]]


Setelah kita setup perangkat selanjutnya kita akan bahas bagaimana cara memproses data yang kita jalankan.

[[https://user-images.githubusercontent.com/36441664/123180352-524ed800-d4b5-11eb-861d-c6a2db6b048f.png]]

Misal Anda mencipta banyak lagu. Apakah bisa Anda tetapkan mana yg bakal laku? Salah satu jalan adalah simulasikan ide² yang ada. Jika perlu 1000 ide. Lalu uji semuanya. Semakin detil semakin baik.

[[https://user-images.githubusercontent.com/36441664/123180349-51b64180-d4b5-11eb-85b4-49f46b622ac3.png]]

Disini bisa Anda kumpulkan 1000 lagu yang beneran laku sebagai Dataset dan lagu yang akan Anda rilis sebagai Data train. Yang diinput bukan lagunya tapi data² dari karakteristiknya.

Data lagu ini kita konversi ke ''[[Format CSV|https://en.wikipedia.org/wiki/Comma-separated_values]]''. Setiap Ploppy ada 1.44MB, jadi itu muat kira 10 rb baris. Jika masih kurang datanya kita kompres pakai [[WinRar|https://www.win-rar.com/start.html?&L=0]].

Hasilnya bisa masuk 100rb baris per Floppy.<br>
Berikut kita bahas detil algoritmanya.

====Umum====

* [[Obtain Floppy Image Files|https://paulski.com/zpages.php?id=1712]]
* [[Cara Repair Windows 7 Tanpa Install Ulang|https://trestleontenth.com/cara-repair-windows-7/]]

[[https://user-images.githubusercontent.com/36441664/123491057-fcf30200-d63f-11eb-9438-64f105324cfc.jpg]]
[[<img src=https://user-images.githubusercontent.com/36441664/123491169-46435180-d640-11eb-8f84-f55b0dfcb50c.png>|https://en.wikipedia.org/wiki/Floppy_disk#Use_in_the_early_21st_century]]

====Khusus====

* [[How to enable BitLocker encryption without a TPM chip in Windows|https://www.digitalcitizen.life/how-enable-bitlocker-without-tpm-chip-windows-7-windows-8/]]

[[https://user-images.githubusercontent.com/36441664/123493300-375f9d80-d646-11eb-969e-517b9db10f44.png]]
[[https://user-images.githubusercontent.com/36441664/123530426-356c0c00-d724-11eb-992b-04555cd2e096.png]]
[[https://user-images.githubusercontent.com/36441664/123493266-23b43700-d646-11eb-85d6-3b81127d489f.png]]

===System===

* [[Trusted Platform Module Technology Overview|https://docs.microsoft.com/en-us/windows/security/information-protection/tpm/trusted-platform-module-overview]]
* [[Find Windows 11 specs, features and computer requirements|https://www.microsoft.com/en-id/windows/windows-11-specifications]]

[[https://user-images.githubusercontent.com/36441664/123529786-1ff3e380-d71e-11eb-83b0-801878964651.png]]
[[https://user-images.githubusercontent.com/36441664/123529790-21bda700-d71e-11eb-8d44-73f2f1e94f5c.png]]
[[Docker-Builds#korelasi|<img src=https://user-images.githubusercontent.com/36441664/123414234-d7351100-d5dd-11eb-8a85-2708037a5b3c.png>]]
[[https://user-images.githubusercontent.com/36441664/123420859-4a428580-d5e6-11eb-827d-4c7363404ffd.png]]
[[https://user-images.githubusercontent.com/36441664/123424569-377e7f80-d5eb-11eb-9c85-1f5d72f14eed.png]]

====Filosofi====

[[https://user-images.githubusercontent.com/36441664/124619169-9d4bf080-dea2-11eb-9198-e0fa0bcd8a0b.png]]

====Analogi====
===Pattern===
====Outlook====
====Scheme====

==Realisasi==
===Korelasi===
====Grounds====
====Diagram====
===Template===
====Package====
====Updating====
===Delivery===
====Branching====

====Manuscript====
==''Referensi''==

