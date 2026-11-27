# Hospital Report

Bu Power BI hesabatı xəstəxananın beş şöbəsi üzrə xəstə qəbullarını, xəstələrin statusunu və xərcləri bir səhifədə göstərir. **Şöbə** filtri ilə Cərrahiyyə, Kardiologiya, Nevrologiya, Pediatriya və Təcili Yardım üzrə göstəricilərə baxmaq olar.

## Hesabatda nə var?

| Bölmə | Göstəricilər |
| --- | --- |
| KPI kartları | Aylıq büdcə, dərman xərci, aylıq qəbul sayı, həkim qeydlərinin sayı və müalicə xərci |
| Xəstə statusu | Evə buraxılmış, müalicə olunan və reanimasiyada olan xəstə qeydləri |
| Qəbul növü | Təcili, planlı və kritik qəbulların payı |
| Təkrar qəbul | Təkrar qəbul edilən və edilməyən xəstə qeydlərinin payı |
| Sığorta | Özəl və icbari sığortası olan, eləcə də sığortası olmayan xəstə qeydlərinin payı |
| Şöbələr üzrə müqayisə | Dərman xərcləri, xəstə qeydlərinin sayı və cədvəldə unikal həkimlərin sayı |

## Hesabatdan seçilmiş nəticələr

- Göstərilən 100 qəbul qeydindən 56-sı təcili, 36-sı planlı, 8-i kritikdir.
- Təkrar qəbul kimi işarələnən qeydlərin payı 14%-dir.
- Xəstə statusu üzrə 67 qeyd evə buraxılmış, 24 qeyd müalicə olunan, 9 qeyd reanimasiyada olan xəstələrə aiddir.
- Dərman xərci kartında təxminən 68 min AZN, müalicə xərci kartında isə təxminən 237 min AZN göstərilir.

Həkim kartı **Həkim** sahəsindəki dolu qeydləri sayır. Şöbə cədvəli həmin sahədəki unikal dəyərləri sayır. Qəbul vizuallarında say **Xəstə_ID** sahəsi dolu olan qeydlərə əsaslanır.

## Layihə faylları

- `Hospital Report.pbix` — Power BI Desktop hesabatı.
- `Xəstəxana source.xlsx` — hesabatın Excel mənbə faylı.

## Necə açılır?

1. `Hospital Report.pbix` faylını Power BI Desktop-da aç.
2. Şöbə üzrə baxmaq üçün hesabatın solundakı **Şöbə** filtrindən seçim et.
3. Məlumatı yeniləyərkən Excel faylının yolu ilə bağlı xəta çıxarsa, **File → Options and settings → Data source settings** bölməsindən `Xəstəxana source.xlsx` faylının hazırkı yolunu seç və **Refresh** et.
4. <img width="1143" height="964" alt="image" src="https://github.com/user-attachments/assets/34689949-2423-4e92-8f14-e1649aa9dfc0" />



