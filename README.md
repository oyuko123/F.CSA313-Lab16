# Лаб 16 — Эцсийн нэгтгэсэн даалгавар

F.CSA313 — Программ хангамжийн чанарын баталгаа ба тест (2026)

## Оюутны мэдээлэл

- Овог нэр: Т. Оюунжаргал
- Оюутны код: B232270149

## Орчны хувилбар (`results/versions.txt`)

```text
openjdk version "17.0.18" 2026-01-20 LTS
OpenJDK Runtime Environment Microsoft-13106358 (build 17.0.18+8-LTS)
OpenJDK 64-Bit Server VM Microsoft-13106358 (build 17.0.18+8-LTS, mixed mode, sharing)
Apache Maven 3.9.9 (8e8579a9e76f7d015ee5ec7bfcdc97d260186937)
Maven home: C:\Users\myagaa\Downloads\apache-maven-3.9.9-bin\apache-maven-3.9.9
Java version: 17.0.18, vendor: Microsoft, runtime: C:\Users\myagaa\.jdk\jdk-17\jdk-17.0.18
Default locale: en_US, platform encoding: Cp1252
OS name: "windows 11", version: "10.0", arch: "amd64", family: "windows"
```

Проект Java 17 target-тай; локал туршилтыг Windows 11 дээр Microsoft OpenJDK 17 болон Maven 3.9.9-ээр хийв.

## Тест дизайн

Тестийн кодоос өмнө [test-design.md](./test-design.md)-д насны зургаан equivalence partition, бүлгийн хэмжээ
ба амралтын өдрийн нэмэлт анги, заагийн утгууд, JUnit тестийн хүлээгдэх үр дүнг спецификацаас тооцож бөглөсөн.

## Үр дүн

| Үе шат | Нотолгоо | Үр дүн |
|---|---|---|
| Starter `clean verify` | [mvn-verify-start.txt](./results/mvn-verify-start.txt), [jacoco-start.csv](./results/jacoco-start.csv) | 8 тест ногоон; 18/18 мөр, 61/61 instruction хамрагдсан. Кодын алдаа үлдсэн байв. |
| Starter PIT | [pit-start.txt](./results/pit-start.txt) | 31 мутант үүсэж, 23 нь алагдсан (74%); 8 ногоон тест алдааг барихад хангалтгүй байсныг харуулсан. |
| Шинэ спецификацийн тест | [mvn-test-red.txt](./results/mvn-test-red.txt) | 23 тестийн 3 тохиолдол унасан; доорх 3 тусдаа кодын алдааг илрүүлсэн. |
| Засварын дараах `clean verify` | [mvn-verify-fixed.txt](./results/mvn-verify-fixed.txt) | 24 тест ногоон; Checkstyle болон JaCoCo-ийн 80% хаалга давсан; мөрийн хамралт 18/18 (100%). |
| PIT — нэмэлт харилцан үйлчлэлийн тестээс өмнө | [pit-before.txt](./results/pit-before.txt) | 32 мутант үүсэж, 32 нь алагдсан (100%); амьд мутант үлдээгүй. |
| PIT — нэмэлт тестийн дараа | [pit-after.txt](./results/pit-after.txt) | 32 мутант үүсэж, 32 нь алагдсан (100%); амьд мутант үлдээгүй. |

### Илэрсэн алдаа ба засвар

| № | Алдаатай кодын байрлал | Спецификаци | Илрүүлсэн тест ба уналт | Засвар |
|---|---|---|---|---|
| 1 | `TicketPricing.java:36`, нас `<= 6` гэж шалгасан | Үнэгүй нас 0–5; 6 настай хүүхэд 5000 төгрөг | `basePriceAtBoundaries(6)`: expected `<5000>` but was `<0>` (`mvn-test-red.txt`) | Хязгаарыг `<= 5` болгов. |
| 2 | `TicketPricing.java:42`, нас `> 65` гэж шалгасан | Ахмадын анги 65–120 нас | `basePriceAtBoundaries(65)`: expected `<4000>` but was `<10000>` (`mvn-test-red.txt`) | Харьцуулалтыг `>= 65` болгов. |
| 3 | `TicketPricing.java:55`, weekend нэмэгдлийг `price / 20`-оор бодсон | Амралтын өдөр суурь үнэ дээр 20% нэмнэ | `finalPriceAtWeekendBoundary(true)`: expected `<12000>` but was `<10500>` (`mvn-test-red.txt`) | Нэмэгдлийг `price * 20 / 100` гэж боддог болгов. |

Алдаа зассан гурван commit тус бүр зөвхөн `src/main` кодыг өөрчилсөн: `f2e39ac`, `5704a6e`, `073a5a5`.
Параметрчилсан нас, бүлэг, weekend заагийн тестүүд 32 мутантыг бүгдийг нь алах болсон. PIT-ийн өмнөх/дараах
оноо ижил 100% байсан тул амьд мутант байхгүй; дараах нэмэлт `groupDiscountFollowsWeekendSurcharge` тест нь
амралтын нэмэгдлийн дараа бүлгийн 15% хөнгөлөлт хэрэгжих дарааллыг 10200 төгрөгөөр тусгайлан баталгаажуулсан.
PIT-ийн HTML тайлан `target/pit-reports/index.html`-д үүссэн бөгөөд `target/` Git-д орохгүй.

## Дүгнэлт

Equivalence partitioning нь насыг зургаан ангид, бүлгийн хэмжээ ба weekend оролтыг нэмэлт ангиудад хувааж өгсөн.
Насны 5/6 заагийн тест 6 настай хүүхдийг буруу үнэгүй болгож байсныг илрүүлсэн.
64/65 заагийн тест ахмадын ангийг 65 биш 66 наснаас эхлүүлсэн алдааг барьсан.
Яг дүн шалгасан weekend тест 20%-ийн оронд 5% нэмэгдэж байсныг илрүүлсэн.
Эхний 8 ногоон тест зөвхөн ангиудын дундах нас, сул weekend чиглэл, ганц бүлгийн утгыг шалгасан тул зааг болон нэмэгдлийн хэмжээг батлаагүй.
JaCoCo 100% мөрийн хамралт нь мөрүүд ажилласныг л харуулсан бөгөөд хүлээгдсэн үр дүн зөв эсэхийг хэмжээгүй.
PIT-ийн starter 74% нь кодын мөрөөр явсан ч буруу нөхцөл, тооцоог илрүүлэх тест дутуу байсныг харуулсан.
Заагийн болон яг дүнгийн assertion-ууд PIT-ийн 32 мутантыг бүгдийг нь алж, 100% mutation score хүргэсэн.
Хосолсон weekend ба бүлгийн тест хөнгөлөлтийн дарааллыг баталсан бөгөөд ижил test-first, улаан-ногоон баримтжуулалтыг бодит өөрчлөлт бүрт ашиглана.

## GitHub ажлын урсгалын нотолгоо

Public remote: [oyuko123/F.CSA313-Lab16](https://github.com/oyuko123/F.CSA313-Lab16). `main` салбар нь pull request,
`build` required check шаарддаг branch protection-той; шууд push-ийг бодитоор туршихад GH013 дүрмээр татгалзсан.
Татгалзсан push-ийн гаралт [direct-push-rejected.txt](./results/direct-push-rejected.txt)-д хадгалагдсан.

- [PR #1 — specification tests](https://github.com/oyuko123/F.CSA313-Lab16/pull/1) эхлээд 3 зориудын тестийн
  уналттай байсан ([улаан CI](https://github.com/oyuko123/F.CSA313-Lab16/actions/runs/49806033865)).
  Үйлдвэрлэлийн гурван засварын дараа [ногоон CI](https://github.com/oyuko123/F.CSA313-Lab16/actions/runs/49806417766)
  амжилттай болж, PR merge commit-оор нэгтгэгдсэн. Насны зааг болон weekend surcharge дээр хоёр inline self-review
  сэтгэгдэл үлдээсэн.
- [PR #2 — mutation score and final lab evidence](https://github.com/oyuko123/F.CSA313-Lab16/pull/2) нь PIT-ийн
  32/32 (100%) үр дүн, шууд push татгалзсан нотолгоо, эцсийн тайланг нэгтгэх өөрчлөлтүүдийг агуулна.

Commit болон merge commit-уудыг Oyuko хэрэглэгчийн GitHub identity-аар үүсгэсэн; Copilot co-author нэмээгүй.
