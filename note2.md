# Layihə haqqında
# Bu analizdə “Superstore” datasetindən istifadə olunmuşdur.
# Məqsəd satış, mənfəət və endirimlər arasındakı əlaqəni araşdırmaqdır.

# Görülən işlər
# - Dataset pandas ilə oxundu və ilkin yoxlanış aparıldı
# - Tarix sütunları (Order Date, Ship Date) datetime formatına çevrildi
# - Çatdırılma müddəti (days_to_ship) hesablandı
# - Region, Category və Sub-Category üzrə qruplaşdırma (groupby) aparıldı
# - Endirim (Discount) ilə mənfəət (Profit) arasındakı əlaqə analiz edildi
# - İllər üzrə satışların dəyişimi (yearly trend) araşdırıldı
# - Qrafiklər vasitəsilə nəticələr vizuallaşdırıldı

# Nəticələr
# 1. West regionu ən yüksək satış göstəricisinə malikdir, South regionu isə ən zəif nəticə göstərir.
# 2. Technology kateqoriyası ən çox mənfəət gətirən kateqoriyadır, Furniture kateqoriyası isə daha aşağı mənfəətə malikdir.
# 3. Tables alt-kateqoriyası mənfi mənfəət göstərir, yəni zərərlə işləyən məhsuldur.
# 4. Endirim artdıqca mənfəət azalır, bu isə endirim ilə mənfəət arasında mənfi əlaqə olduğunu göstərir.