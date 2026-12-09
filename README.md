# DATES by mozy70

> **Test sürümü (v1.0_test).** Bu ilk sürüm sınama amacıyla yayımlanmıştır ve hata içerebilir. Sonuçları kullanmadan önce doğrulayın; gördüğünüz sorunları bu deponun **Issues** bölümünden bildirin.

DATES v4010 karışım tarihleme programının tek HTML dosyası olarak çalışan, bağımsız ve resmî olmayan uygulaması. Kurulum yoktur; hesap tarayıcınızda yapılır. Geliştiren: mozy70.

DATES (Distribution of Ancestry Tracts of Evolutionary Signals), iki kaynak popülasyon arasındaki karışımın kaç nesil önce gerçekleştiğini, hedef bireylerin genomundaki soy kovaryansının genetik mesafeyle azalmasından tahmin eder (Chintalapati, Patterson ve Moorjani 2022).

## İzin, sorumluluk ve iletişim

- DATES by mozy70, DATES v4010'un bağımsız ve resmî olmayan bir uygulamasıdır. DATES yazarlarının ya da bağlı oldukları kurumların ürünü değildir; onların onayını, desteğini ya da programla bir bağını ima etmez. Bu metindeki hiçbir ifade, DATES yazarlarının programı incelediği, test ettiği ya da onayladığı anlamına gelmez.
- Program, DATES'in geliştiricilerinden ve yöntem makalesinin yazarlarından birinin Türkiye saatiyle 9 Aralık 2026 tarihli izniyle yayımlanmaktadır.
- Bu uygulamada çıkabilecek hatalar ve orijinal DATES v4010'dan farklar DATES'e ya da yazarlarına değil, bu uygulamaya ve geliştiricisine (mozy70) aittir. Sorularınızı ve hata bildirimlerinizi DATES yazarlarına değil mozy70'e iletin: bu deponun **Issues** bölümü (https://github.com/mozy70/DATES-by-mozy70/issues).
- Bu ifadeler bir taahhüt ya da garanti değildir; program GNU GPL v3 ve lisansındaki ek şartlar (madde 7 (b), (c)) çerçevesinde, hiçbir garanti olmaksızın sunulur.
- DATES'i geliştiren ve yayımlayan yazarlara teşekkür ederiz.

## İndirme ve çalıştırma

1. `DATES by mozy70 v1.0_test.html` dosyasını indirin.
2. Dosyayı Chrome ya da Edge ile açın (çift tıklama).

Kurulum, R ya da başka bir program gerekmez. Set dosyaları bilgisayarınızdan çıkmaz ve hiçbir sunucuya yüklenmez; program çalışırken internet bağlantısı kullanmaz.

## Kullanım

1. **Veri:** setin dosyalarını ya da klasörünü seçin. Desteklenen biçimler: PLINK (`.bed`, `.bim`, `.fam`), EIGENSTRAT (metin `.geno`, `.snp`, `.ind`) ve PACKEDANCESTRYMAP. Etiket kaynağını ve genetik haritayı denetleyin.
2. **Model:** hedefi (Target) ve iki kaynağı (PopA, PopB) seçin; ön kontrolü ve koşuyu başlatın. Bir kaynağa birden çok etiket ya da tek tek birey eklenebilir; bunlar orijinal programdaki gibi ortak bir etiket altında tek popülasyon olarak işlenir. Hedef kipi: Havuz, Birey birey ya da İkisi.
3. **Sonuçlar:** nesil tahmini ± standart hata, Z, NRMSD, yayımlanmış üç ölçüt (Z > 2, nesil < 200, NRMSD < 0,7), takvim tarihi, eğri ve uyum, artıklar ve jackknife grafikleri. Eğri grafiği varsayılan olarak DATES paketindeki çizim betiğinin görünümüyle (0,5–20 cM) çizilir; bütün aralık da gösterilebilir.
4. **Çıktılar:** klasöre yazma ya da zip; RAW `.txt`, Excel (`.xlsx`), orijinal biçimli dosyalar (`.out`, `.fit`, `.jin`, `.jout`, jackknife dosyaları) ve bilgi bloklu PNG grafikleri. Dosya içerikleri İngilizcedir.

Arayüz 15 dilde kullanılabilir (Türkçe, English, 中文, हिन्दी, Español, Français, العربية, বাংলা, Português, Русский, اردو, Deutsch, 日本語, 한국어, Bahasa Indonesia); dosya çıktıları İngilizcedir. Ayrıntılı kullanım metni programın **Yardım** sekmesindedir.

## Orijinal DATES v4010 ile karşılaştırma

Programın hesap motoru, orijinal DATES v4010 ile aynı sonucu verecek biçimde yazılmış ve orijinalin çıktılarıyla karşılaştırılarak mozy70 tarafından sınanmıştır: 55 testte üretilen 2.405 çıktı dosyasının 2.402'si orijinalin dosyalarıyla bayt bayt aynıdır. Kalan üç dosya tek bir testtendir; fark, kovaryans sütununda yazılan son hanededir (0,000632541 ve 0,000632540) ve o testin sonuç satırı aynıdır.

## Notlar ve sınırlar

- Yayımlanmış ölçütlerin sağlanması karışım olayını tek başına kanıtlamaz; programın "Yorum yardımı" kartı otomatik bir özettir, bilimsel bir sonuç değildir.
- NRMSD (v4010), orijinal programın `.jout` dosyasına yazdığı değerdir (son kromozomu çıkarılmış eğrinin uyumu); NRMSD (full), bütün veriyle yapılan uyumun değeridir. İkisi yan yana gösterilir.
- `numchrom` varsayılanı 22'dir. 23 seçilirse 23. kromozom öteki kromozomlar gibi hesaba girer; X kromozomuna özgü bir işlem uygulanmaz (orijinal programın davranışı da böyledir).
- `nochrom` ile dışlanan kromozom jackknife'ta ağırlığıyla yer almayı sürdürür (orijinal programın davranışı; değiştirilmemiştir).
- Jackknife dosyalarının adı orijinalde `<hedef>.out:<k>` biçimindedir; Windows dosya adlarında ":" kullanılamadığı için `<hedef>.out_<k>` yazılır.
- Büyük setler belleğe bütünüyle alınmaz, parça parça okunur (14,4 GB'lık PLINK `.bed` paneliyle denenmiştir).
- Klasör erişimi (File System Access) sunmayan tarayıcılarda klasör seçme ve klasöre yazma çalışmaz; dosya seçme ve indirme çalışır.
- Bu sürüm tek model koşar; toplu analiz yoktur.

## Dosyalar

- `DATES by mozy70 v1.0_test.html`: program (tek dosya; hesap motoru ve grafik kitaplığı gömülüdür)
- `README.md`: bu dosya
- `LICENSE`: GNU Genel Kamu Lisansı sürüm 3

## Atıf

Sonuçları kullanırken yöntemin makalesine atıf yapın:

Chintalapati M, Patterson N, Moorjani P (2022). The spatiotemporal patterns of major human admixture events during the European Holocene. eLife 11:e77625. https://doi.org/10.7554/eLife.77625

Kullandığınız programı da belirtin: DATES by mozy70 v1.0_test (DATES v4010'un bağımsız, resmî olmayan uygulaması). Orijinal program: https://github.com/MoorjaniLab/DATES_v4010

---

# DATES by mozy70 (English)

> **Test version (v1.0_test).** This first release is published for testing and may contain errors. Verify results before you use them and report any problem in the **Issues** section of this repository.

An independent, unofficial implementation of the DATES v4010 admixture dating program that runs as a single HTML file. There is nothing to install; all computation happens in your browser. Developed by mozy70.

DATES (Distribution of Ancestry Tracts of Evolutionary Signals) estimates how many generations ago two source populations mixed, from the decay of ancestry covariance with genetic distance in the genomes of the target individuals (Chintalapati, Patterson and Moorjani 2022).

## Permission, responsibility and contact

- DATES by mozy70 is an independent, unofficial implementation of DATES v4010. It is not a product of the DATES authors or of their institutions, and it implies no endorsement, support or affiliation on their part. Nothing in this text means that the DATES authors have reviewed, tested or approved the program.
- This program is published with the permission, dated 9 December 2026 (Türkiye time), of one of the developers of DATES and authors of its method paper.
- Any errors in this implementation, and any differences from the original DATES v4010, belong to this implementation and its developer (mozy70), not to DATES or its authors. Please send questions and bug reports to mozy70, not to the DATES authors: use the **Issues** section of this repository (https://github.com/mozy70/DATES-by-mozy70/issues).
- These statements are not an undertaking or a warranty; the program is provided under the GNU GPL v3 and the additional terms of its licence (section 7 (b), (c)), without any warranty.
- We thank the authors of DATES for developing and publishing the method.

## Download and run

1. Download `DATES by mozy70 v1.0_test.html`.
2. Open the file with Chrome or Edge (double-click).

No installation, no R and no other program is needed. The dataset files never leave your computer and are not uploaded to any server; the program does not use an internet connection while it runs.

## Usage

1. **Data:** choose the files or the folder of the dataset. Supported formats: PLINK (`.bed`, `.bim`, `.fam`), EIGENSTRAT (text `.geno`, `.snp`, `.ind`) and PACKEDANCESTRYMAP. Check the label source and the genetic map.
2. **Model:** choose the target and the two sources (PopA, PopB); start the pre-check and the run. Several labels or individual samples can be added to one source; as in the original program they are treated as one population under a common label. Target mode: Pooled, Individual or Both.
3. **Results:** generation estimate ± standard error, Z, NRMSD, the three published criteria (Z > 2, generations < 200, NRMSD < 0.7), calendar date, and the curve-and-fit, residual and jackknife plots. By default the curve plot uses the view of the plot script in the DATES package (0.5–20 cM); the full range can also be shown.
4. **Outputs:** write to a folder or download a zip; RAW `.txt`, Excel (`.xlsx`), original-format files (`.out`, `.fit`, `.jin`, `.jout`, jackknife files) and PNG plots with an information block. File contents are in English.

The interface is available in 15 languages (Türkçe, English, 中文, हिन्दी, Español, Français, العربية, বাংলা, Português, Русский, اردو, Deutsch, 日本語, 한국어, Bahasa Indonesia); file outputs are in English. The detailed user guide is on the **Help** tab of the program.

## Comparison with the original DATES v4010

The computation engine is written to give the same results as the original DATES v4010 and has been tested by mozy70 by comparison with the outputs of the original: of the 2,405 output files produced in 55 tests, 2,402 are byte-identical to the files of the original. The remaining three files belong to a single test; the difference is in the last written digit of the covariance column (0.000632541 versus 0.000632540), and the result line of that test is identical.

## Notes and limits

- Meeting the published criteria does not by itself prove an admixture event; the "Interpretation help" card of the program is an automatic summary, not a scientific result.
- NRMSD (v4010) is the value the original program writes to its `.jout` file (the fit of the curve with the last chromosome left out); NRMSD (full) is the value of the fit to all data. Both are shown side by side.
- The default of `numchrom` is 22. With 23, chromosome 23 enters the calculation like any other chromosome; no X-specific treatment is applied (the original program behaves the same way).
- A chromosome excluded with `nochrom` still takes part in the jackknife with its weight (behaviour of the original program; not changed).
- In the original the jackknife files are named `<target>.out:<k>`; because ":" cannot be used in Windows file names they are written as `<target>.out_<k>`.
- Large datasets are not loaded into memory as a whole; they are read in pieces (tried with a 14.4 GB PLINK `.bed` panel).
- In browsers without folder access (File System Access), choosing a folder and writing to a folder do not work; choosing files and downloading do.
- This version runs one model at a time; there is no batch analysis.

## Files

- `DATES by mozy70 v1.0_test.html`: the program (single file; the computation engine and the plotting library are embedded)
- `README.md`: this file
- `LICENSE`: GNU General Public License version 3

## How to cite

When you use the results, please cite the paper of the method:

Chintalapati M, Patterson N, Moorjani P (2022). The spatiotemporal patterns of major human admixture events during the European Holocene. eLife 11:e77625. https://doi.org/10.7554/eLife.77625

Please also name the program you used: DATES by mozy70 v1.0_test (an independent, unofficial implementation of DATES v4010). The original program: https://github.com/MoorjaniLab/DATES_v4010

---

## Lisans / License

Telif Hakkı (C) 2026 mozy70

Bu program özgür yazılımdır: Free Software Foundation tarafından yayımlanan GNU Genel Kamu Lisansı sürüm 3 hükümlerine ve aşağıdaki ek şartlara uygun olarak yeniden dağıtılabilir ve/veya değiştirilebilir. Program HİÇBİR GARANTİ OLMAKSIZIN dağıtılmaktadır; ayrıntılar için GNU Genel Kamu Lisansı'na bakınız (`LICENSE`).

GNU GPL v3 madde 7 uyarınca ek şartlar:
(b) "DATES by mozy70" yazar atfı, kaynak dosyalarda ve bu programı ya da değiştirilmiş bir sürümünü içeren her eserin gösterdiği yasal bildirimlerde korunmalıdır.
(c) Değiştirilmiş sürümler orijinalden farklı olduğu makul biçimde belirtilerek işaretlenmeli ve orijinal sürüm olarak sunulmamalıdır.

Copyright (C) 2026 mozy70

This program is free software: you can redistribute it and/or modify it under the terms of the GNU General Public License version 3 as published by the Free Software Foundation, with the additional terms below. This program is distributed WITHOUT ANY WARRANTY; see the GNU General Public License for details (`LICENSE`).

Additional terms under GNU GPL v3 section 7:
(b) The author attribution "DATES by mozy70" must be preserved in the source files and in the Appropriate Legal Notices displayed by any work containing this program or a modified version of it.
(c) Modified versions must be marked in reasonable ways as different from the original version and must not be presented as the original.

## Üçüncü taraf bildirimleri / Third-party notices

Taşınan kodun ve gömülü kitaplığın telif ve lisans metinleri programın içinde aynen yer alır (HTML dosyasının başındaki açıklama bölümü ve Yardım → Yasal bildirimler). / The copyright and licence texts of the ported code and of the embedded library are reproduced verbatim inside the program (the comment at the top of the HTML file and Help → Legal notices).

- DATES v4010 (https://github.com/MoorjaniLab/DATES_v4010): the program is written to give the same results as this version. Method: Chintalapati, Patterson and Moorjani (2022), cited above.
- Broad Institute code used by DATES v4010 (`nicksrc/LICENSE.txt` of DATES v4010; the same text is `src/LICENSE.txt` of ADMIXTOOLS): Copyright (c) 2009-2016, Broad Institute, Inc.; BSD-style licence.
- EIGENSOFT (https://github.com/DReichLab/EIG), source of the `hashit` / `hasharr` identifier hash (`admutils.c`, `mcio.c`): Copyright (c) 2006-2016, Broad Institute, Inc. and Harvard Medical School; BSD-style licence.
- GNU Scientific Library, `multimin/simplex2.c` (Nelder-Mead simplex minimizer): Copyright (C) 2007, 2008, 2009 Brian Gough; Copyright (C) 2002 Tuomo Keskitalo, Ivo Alxneit; GNU GPL version 3 or later.
- GNU C Library: the `random()` sequence (reimplemented).
- plotly.js v4.3.1, basic bundle (https://github.com/plotly/plotly.js), embedded for the plots: Copyright (c) 2016-2024 Plotly Technologies Inc.; MIT licence.
