# JANIX Nano Core x86

Legacy / Industrial 32-bit Linux distribution

Created by Jan Vejvoda  
Czech Republic · August 2026  
www.jvelektronika.cz

JANIX Nano Core x86 is intended for older and industrial 32-bit computers. It is not the x64 desktop edition.

## Main features

JANIX Aero desktop, 32-bit x86, XFCE, graphical installer with install-beside support, PenMount DMC9000 support, touch calibration, Wi-Fi, JANIX Start, JANIX Text, JANIX Installer, JANIX Keyboard, JANIX Calculator, JANIX Task Manager, JANIX System Information, JANIX Updates, JANIX Industrial, LibreOffice Writer and Calc, and Firefox ESR.

## Installation

1. Download `JANIX_NANO_CORE_x86_v17_PUBLIC.iso`.
2. Verify its SHA-256 against `SHA256SUMS.txt`.
3. Write it to a bootable USB drive with a suitable ISO/DD tool.
4. Boot the computer in BIOS/Legacy mode.
5. Start the graphical installer.

Back up all important data before installation. Installation is local from the ISO; no network installer or netboot workflow is used.

## Known limitations

- 32-bit x86 release with a legacy BIOS focus.
- Automatic NTFS shrinking is not supported.
- Install-beside needs enough already-unallocated space where filesystem shrinking is unsupported.
- Performance depends strongly on the hardware; modern heavy websites may be demanding on systems with 1 GB RAM.

See `DISCLAIMER.txt`, `LICENSE-JANIX.txt`, `THIRD-PARTY-LICENSES.txt`, and `SOURCE.md` before redistribution.


<img width="1465" height="1074" alt="vejvy janix" src="https://github.com/user-attachments/assets/eb0b641c-7607-4cd5-8fb2-87c2f86154ff" />


JANIX Nano Core x86

První veřejně dostupná testovací verze. 

Vzhledem k určení na starší průmyslový počítač s dotykovým panelem je celé rozhraní velice jednoduché a je nutné s tím počítat. Velice profesionální verze JANIXU bude x64

Vlastní aplikace:

-Instalační služba s podporou vlastních instalačních souborů .janix (umožňuje snadno rozeznat mnou vydané aktualizace a opravy)

-90% Grafického rozhraní, zbývající část je dostupné free

-Správce spuštěných aplikací a procesů a ukazatel grafického vytížení CPU/HDD/SÍTĚ/WiFi

-Textový editor kompatibilní s formáty poznámkové bloku z Windows (podpora kopírování a vkládání vč. terminálu)

-Kalkulačka

-SW klávesnice

-Centrum pro dotykové ovládání a kalibraci

-GPIO Industrial s automatickou detekcí kompatibilního rozhraní

Mnoho dalších funkcí.

---Grafické rozhraní z JANIX x64 bude v budoucnu přeneseno na současný JANIX Nano Core x86
JANIX x64 bude mít komplexní vlastní UI, žádné kopírování, nebo grafická úprava KDE. JANIX bude mít svou vlastní IDENTITU.

V případě nálezu chyb v x86 mi můžete poslat podnět k opravě avšak x86 verze není aktuálně prioritou.
