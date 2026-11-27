# Afet sonrası bina hasarı segmentasyonu

Afet öncesi ve sonrası uydu görüntülerinden bina konumunu ve hasar düzeyini tahmin eden U-Net deneyleri. Piksel etiketleri arka plan, hasarsız, hafif hasarlı, ağır hasarlı ve yıkılmış binadır. Değerlendirme 255 değerli pikselleri dışarıda bırakır.

## Doğrulama sonuçları

Florence kasırgası ve Palu tsunamisinden toplam 432 sahne. Foreground mIoU dört bina sınıfının, hasar mIoU ise üç hasarlı sınıfın IoU ortalamasıdır. Toplam skorlar iki afetin piksel sayımları birleştirilerek hesaplanır.

| Model | Foreground mIoU | Hasar mIoU |
|---|---:|---:|
| Siamese ResNet34 U-Net (Model 4) | %29,40 | %18,74 |
| Dengeli örneklemeli ResNet34 (Model 5) | %29,24 | %19,02 |
| Model 4 ve 5 ortalaması | %32,88 | %23,02 |
| xView2 birincilik çözümü, hazır ağırlıklar | %69,55 | %65,39 |

Hazır referans, yarışmanın train ve tier3 verileriyle eğitilmiştir. Florence ve Palu proje modellerinin eğitiminden ayrılmıştır, ancak referansın eğitim verileriyle örtüşme olasılığı vardır. Bu tablo aynı sahnelerdeki tahminleri karşılaştırır. Afet ve sınıf düzeyindeki skorlar ile eğitim grafikleri [results](results/) klasöründedir.

## Veriyi hazırlama

1. [xBD verisini](https://xview2.org/) veri sağlayıcısının erişim ve kullanım koşulları kapsamında edinin. Eğitim görüntülerini ve JSON bina etiketlerini depo kökünde sırasıyla `data/train/train/images/` ve `data/train/train/labels/` altına, test görüntülerini `data/test/test/images/` altına yerleştirin. Ham görüntüler ve model ağırlıkları ayrıca edinilir.
2. Python ortamında `python -m pip install -r requirements.txt` komutunu çalıştırın. Yerel eğitim için makinenizdeki CUDA sürümüyle uyumlu PyTorch kurulumu kullanın.
3. `notebooks/` dizininden Jupyter başlatın. Önce [EDA](notebooks/EDA.ipynb), ardından [preprocessing](notebooks/preprocessing.ipynb) hücrelerini sırayla çalıştırın. EDA sahne ve bina tablolarını, ön işleme de etiket maskelerini ve yama listelerini üretir. Deneyde kullanılan sabit bölmeler, yama listeleri ve sınıf ağırlıkları [data/processed](data/processed/) altındadır.
4. Colab için hazırlanan `data/` klasörünü, ZIP içinde `data/processed/train_patches.csv` bulunacak şekilde `Second-Project.zip` olarak arşivleyip Google Drive ana dizinine yükleyin. GPU çalışma zamanı seçin. Notebook ilk hücrede Drive erişimi ister ve arşivi Colab diskine açar.

## Deney sırası

| Notebook | Kullanım |
|---|---|
| [training](notebooks/training.ipynb) | Yerel ortamda temel U-Net eğitimi |
| [training_colab](notebooks/training_colab.ipynb), [training_colab_optimized](notebooks/training_colab_optimized.ipynb) | Temel modelin Colab sürümleri. Aynı kayıt klasörünü kullanırlar; birini seçin. |
| [training_colab_siamese_resnet34](notebooks/training_colab_siamese_resnet34.ipynb) | Model 4. ImageNet başlangıçlı ortak ResNet34 ile iki tarihli eğitim. |
| [model5_resnet34_balanced](notebooks/model5_resnet34_balanced.ipynb) | Model 5. Ağır hasarlı yama örneklemesi ve geometrik dönüşümler. |
| [model4_model5_ensemble_eval](notebooks/model4_model5_ensemble_eval.ipynb) | Model 4 ve 5 tamamlandıktan sonra iki modelin sınıf olasılıklarını ortalar. |
| [model6_hierarchical](notebooks/model6_hierarchical.ipynb) | Model 4 ağırlıklarından başlayarak bina ve hasar çıkışlarını birlikte eğitir. |
| [xview2_reference_fast_colab](notebooks/xview2_reference_fast_colab.ipynb) | Hazır referans modelleriyle tam sahne tahmini. Tamamlanan maskeleri Drive'da saklar. Karşılaştırma tablosu için önce Model 4+5 değerlendirmesini çalıştırın. |
| [xview2_reference_colab](notebooks/xview2_reference_colab.ipynb) | Orijinal tahmin betiklerini sahne grupları üzerinde çalıştıran alternatif. |

Colab notebook'ları eğitim ağırlıklarını Drive'da deney adına göre ayrı klasörlere yazar. Referans notebook'u üçüncü taraf kodunu ve ağırlıkları indirir. Kaynak projedeki erken birleştirme ve ilk Siamese deneylerine ait karşılaştırma kayıtları, varsa Drive'dan okunur.

## Kaynaklar

- [xBD veri kümesi ve makalesi](https://arxiv.org/abs/1911.09296)
- [Victor Durnov'un xView2 birincilik çözümü ve lisansı](https://github.com/vdurnov/xview2_1st_place_solution)
- [Yarışma tarafından yayımlanan model ağırlıkları](https://github.com/DIUx-xView/xView2_first_place/releases/tag/final)
