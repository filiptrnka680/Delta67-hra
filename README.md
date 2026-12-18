# Delta 67 DX12 · Ba Lang R14

Taktická hra pro Windows x64 s DirectX 12. Pro místní zápas můžeš hrát s boty. Pro společnou hru potřebují všichni stejnou verzi a důvěryhodnou soukromou síť.

**[Stáhnout instalátor pro Windows](https://github.com/filiptrnka680/Delta67-hra/releases/download/dx12/Delta67-DX12.zip)**

1. Rozbal celý ZIP do vlastní prázdné složky, do které můžeš zapisovat.
2. Spusť `AKTUALIZOVAT.cmd`. První instalace stáhne přibližně 2,3 GB dat. Ponech asi 9 GB volného místa pro sestavení a kontrolu souborů.
3. Po instalaci hru otevřeš přes `Delta67.exe`. Pro další aktualizace znovu spusť `AKTUALIZOVAT.cmd`. Aktualizátor kontroluje podpis vydání a stahuje jen potřebné části.
4. V nabídce vyber hru s boty, stranu a výstroj. Ovládání najdeš pod F2. F1 ukládá hlášení a případné přílohy místně do `reporty-dx12`.

Od vydání 3 používají USA i VC ve výchozím nastavení pohyb B. K porovnání pohybu pěšáků ve 4K slouží `Pohyb-A.cmd`, `Pohyb-B.cmd` a `Pohyb-C.cmd`. B má výraznější přenos váhy než A. C přidává předklon.

### Přechod z předchozí verze

Pokud máš Unity v110, zavři hru a spusť původní `AKTUALIZOVAT.bat`. První krok nahradí dosavadní herní soubory přechodovým spouštěčem. Po spuštění stáhne podepsanou hru do podsložky `DX12`. Při výpadku stahování spusť aktualizaci znovu. Místní složka `reporty` zůstane zachovaná. Nová hlášení patří do `DX12/reporty-dx12`.

[Podrobnosti vydání R14](https://github.com/filiptrnka680/Delta67-hra/releases/tag/dx12)
