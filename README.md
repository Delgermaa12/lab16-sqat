# Лаб 16 — Тасалбарын үнийн тест ба засвар

Оюутан: О.Дэлгэрмаа
Оюутны код: B232270024

GitHub: https://github.com/Delgermaa12/lab16-sqat

## Орчны хувилбар

```text
openjdk version "17.0.19" 2026-04-21
OpenJDK Runtime Environment (build 17.0.19+10-1-deb12u2-Debian)
OpenJDK 64-Bit Server VM (build 17.0.19+10-1-deb12u2-Debian, mixed mode, sharing)
Apache Maven 3.9.9
Maven home: /usr/share/maven
Java version: 17.0.19, vendor: Debian, runtime: /usr/lib/jvm/java-17-openjdk-amd64
Default locale: en_US, platform encoding: UTF-8
OS name: "linux", version: "6.12.122+deb13-amd64", arch: "amd64"
```

Командын бүрэн гаралт: [`results/versions.txt`](./results/versions.txt).

## Тестийн дизайн ба урсгал

EP, BVA, JUnit тестийн төлөвлөгөө: [`test-design.md`](./test-design.md). Дизайныг тестээс өмнөх `374bc33` commit-д хийсэн; GitHub ruleset үүсгэж `main` хамгаалахаас өмнөх тул эхний commit-оор main-д орсон бөгөөд PR #1-ийн branch-д харагдахгүй. PR #1-д 8 эхлэлийн тестийг хадгалж, 18 параметртэй/нэмэлт шалгалт нэмж нийт 26 тест болгосон. Эхний тест-only push `5ae51b2` GitHub Checks дээр улаан болсон ([failed CI run](https://github.com/Delgermaa12/lab16-sqat/actions/runs/50642473125)); 3 өөр кодын алдааг зассаны дараах `0402485` push ногоон болсон ([passed CI run](https://github.com/Delgermaa12/lab16-sqat/actions/runs/50642664787)). Локал нотолгоо: [`results/mvn-test-red.txt`](./results/mvn-test-red.txt), [`results/mvn-verify-fixed.txt`](./results/mvn-verify-fixed.txt).

## Илэрсэн алдаа

| № | Кодын байрлал, алдаа | Спецификацийн дагуу | Барьсан тест ба улаан гаралт |
|---|----------------------|---------------------|-------------------------------|
| 1 | `TicketPricing.java:36` — `age <= 6` нь 6-г үнэгүй ангилалд оруулсан | 6 нас хүүхдийн ангилалд орж 5000 төгрөг | `basePriceAtChildBoundaries`: `expected: <5000> but was: <0>` |
| 2 | `TicketPricing.java:42` — ахмад настны шалгалт `age > 65` | 65 наснаас 4000 төгрөгийн ахмадын үнэ үйлчилнэ | `basePriceAtSeniorBoundaries`: `expected: <4000> but was: <10000>` |
| 3 | `TicketPricing.java:55` — weekend нэмэгдэл 5% (`price / 20`) байсан | 20%; том хүний үнэ 10000-аас 12000 болно | `finalPriceAtWeekendBoundary`: `expected: <12000> but was: <10500>`; `groupDiscountFollowsWeekendIncrease`: `expected: <10200> but was: <8925>` |

Гурав дахь алдаанаас хоёр тест унасан; энэ нь хоёр тусдаа алдаа биш. Засвар бүр зөвхөн production кодыг өөрчилсөн тусдаа commit.

## Coverage ба mutation

JaCoCo эхлэл: `LINE_MISSED=0`, `LINE_COVERED=18` буюу 100% мөрийн хамралт; [`results/jacoco-start.csv`](./results/jacoco-start.csv). Зассан төслийн `mvn clean verify` 26 тестийг амжилттай ажиллуулж, Checkstyle болон 80%-ийн coverage хаалгыг давсан.

| Хэмжилт | Мутант үүсгэсэн | Алсан | Score | Нотолгоо |
|---------|----------------:|------:|------:|----------|
| Starter-ын 8 тест | 31 | 23 | 74% | [`results/pit-start.txt`](./results/pit-start.txt) |
| Хилийн тестүүдийн дараах өмнөх хэмжилт | 32 | 32 | 100% | [`results/pit-before.txt`](./results/pit-before.txt) |
| Дараах хэмжилт | 32 | 32 | 100% | [`results/pit-after.txt`](./results/pit-after.txt) |

Эндэх “өмнөх” гэдэг нь mutation сайжруулалтын ажлын эхний хэмжилт: boundary тестүүд нэмэгдсэний дараа 32/32 аль хэдийн алсан байв. PIT-ийн дараах ажиллуулалт ижил production болон тестийн код дээр дахин баталгаажуулалт хийсэн; код өөрчлөгдөөгүй учир хоёр тайлан хоёулаа 32/32, 100%, 0 амьд мутант. Иймээс нэмэлт тест зохиомлоор нэмээгүй. Starter-ын 31-ээс дараагийн хувилбарын 32 мутант болсон нь алдаатай weekend тооцоог `price / 20`-оос `price * 20 / 100` болгон зассаны дараах PIT scan юм: Math mutator энэ шинэ арифметик илэрхийлэлд нэгээр олон (4 → 5) мутант үүсгэсэн; бусад бүлгийн тоо ижил. Жишээ нь PIT тайланд `groupSize >= 10` нөхцөлийн boundary mutant алуулсан гэж байна; `finalPriceAtGroupDiscountBoundary` тест 9 ба 10 хүний утгаар тэр босгыг шууд шалгана. Weekend-ийн conditional болон тооцооны мутантууд ч `finalPriceAtWeekendBoundary`-ийн false/true үед яг үнэ шалгалтаар алуулсан.

## GitHub ба review

- [PR #1 — улаан → ногоон](https://github.com/Delgermaa12/lab16-sqat/pull/1) — merged.
- [PR #2 — mutation score ба тайлан](https://github.com/Delgermaa12/lab16-sqat/pull/2) — энэ тайлангийн өөрчлөлт.
- `main` branch ruleset: PR шаардлагатай, `build` status check шаардлагатай, approvals 0, bypass хоосон, force push/deletion хориглосон.
- Шууд push татгалзсан бодит гаралт: [`results/direct-push-rejected.txt`](./results/direct-push-rejected.txt).
- PR #1-ийн self-review: [correctness болон test quality чиглэлийн 2 inline comment](https://github.com/Delgermaa12/lab16-sqat/pull/1#pullrequestreview-6430984846).
- Self-review comment-уудыг PR #1 merge хийгдсэний дараа GitHub Files changed-ийн тухайн test мөрүүдэд холбон нэмсэн.

## Дүгнэлт

EP нь насыг хүчинтэй ба үнийн ангиудад хувааж, хүчингүй насны утгуудыг ил тод шалгахад тусалсан. BVA-ийн 5/6 заагийн тест 6 насыг үнэгүйд тооцсон алдааг барьсан. 64/65 заагийн тест ахмадын үнэ 65 наснаас эхлэх ёстойг баталсан. Weekend-ийн яг үнийг шалгасан assertion 20%-ийн оронд 5% нэмсэн алдааг илрүүлсэн. Weekend болон бүлгийн хөнгөлөлтийг хамтад нь шалгасан тест хөнгөлөлт нэмэгдлийн дараа тооцогдохыг батлав. Starter-ын 8 ногоон тестүүд ангиудын дундах утгуудыг сонгож, weekend-ийн зөвхөн өсөх чиглэлийг шалгасан тул зааг болон хувь хэмжээний зөрүүг олоогүй. JaCoCo-ийн 100% мөрийн хамралт код ажилласныг л харуулсан бөгөөд зөв тооцоолол гэдгийг батлаагүй. Эхний PIT score 74% байсан бол заагийн тестүүд бүх 32 мутантыг алж 100% болгосон. Бодит ажилд спецификациас EP/BVA үүсгэж, тестийг засвараас өмнө ажиллуулж, CI болон mutation тайлангаар үлдсэн сохор цэгийг нотлох нь үр дүнтэй.
