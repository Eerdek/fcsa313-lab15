# Лаборатори №15 — Git workflow, PR review, CI

**Оюутан:** Эрдэнэбаяр
**Оюутны код:** B232270136
**Хичээл:** F.CSA313 — Программ хангамжийн чанарын баталгаа ба тест (2026)
**Хэлбэр:** Ганцаарчилсан (Хэсэг 3-ын solo хувилбар): self-review болон AI review хийсэн.
**GitHub:** Eerdek

`results/versions.txt`:

```
openjdk version "17.0.20.1" 2026-08-18
OpenJDK Runtime Environment Temurin-17.0.20.1+1 (build 17.0.20.1+1)
OpenJDK 64-Bit Server VM Temurin-17.0.20.1+1 (build 17.0.20.1+1, mixed mode, sharing)
Apache Maven 3.9.9 (8e8579a9e76f7d015ee5ec7bfcdc97d260186937)
Maven home: C:\Users\THE_FEDzUP\tools\apache-maven-3.9.9
Java version: 17.0.20.1, vendor: Eclipse Adoptium, runtime: C:\Program Files\Eclipse Adoptium\jdk-17.0.20.101-hotspot
Default locale: en_US, platform encoding: Cp1252
OS name: "windows 11", version: "10.0", arch: "amd64", family: "windows"
```

**Орчны тэмдэглэл:**
- Ажлыг Windows 11, Temurin JDK 17, Maven 3.9.9 орчинд хийсэн.
- Хавтасны зам кирилл үсэгтэй тул JaCoCo agent-ийн зам эвдэрдэг. Иймээс `mvn`-ийг тухайн хавтас руу заасан ASCII junction-аас (`C:\THE_FEDzUP\lab15-ci`) ажиллуулсан.
- Гаралтыг `tee`-ийн оронд `cmd /c "mvn -B verify > results\....txt 2>&1"` тушаалаар хадгалсан.
- CI (GitHub Actions, ubuntu) ижил `mvn -B verify`-г ажиллуулдаг. Job-ийн нэр нь `build`.

CI-ийн хаалгууд: **Checkstyle** (validate) → **Surefire** (test) → **JaCoCo** (verify, шугамын хамралт ≥ 80%).

## Хэсэг 1 — main-ийг хамгаалах (ruleset)

`Settings → Rules → Rulesets` хэсэгт **protect-main** нэртэй ruleset үүсгэсэн:

| Тохиргоо | Утга |
|---|---|
| Enforcement | Active |
| Target | Default branch (`main`) |
| Bypass list | хоосон (admin ч тойрч чадахгүй) |
| Require a pull request before merging | идэвхтэй, required approvals = 0 (solo хувилбар тул өөрийн PR-аа approve хийх боломжгүй) |
| Require status checks to pass | `build` (GitHub Actions), "Require branches to be up to date" идэвхтэй |
| Block force pushes | идэвхтэй (non_fast_forward) |
| Restrict deletions | идэвхтэй |

`main` руу шууд push хийхэд татгалзсан (`results/direct-push-rejected.txt`):

```
remote: error: GH013: Repository rule violations found for refs/heads/main.
remote: - Changes must be made through a pull request.
remote: - Required status check "build" is expected.
 ! [remote rejected] main -> main (push declined due to repository rule violations)
```

## Хэсэг 2–3 — PR #1: multiply / divide

PR: https://github.com/Eerdek/fcsa313-lab15/pull/1 (squash merge хийсэн)

- `multiply`, `divide` методуудыг нэмсэн. `b == 0` үед `IllegalArgumentException("0-д хуваах боломжгүй")` шиднэ. 6 тест нэмсэн: нийт 10 тест (`results/mvn-verify-pr1.txt`).
- PR-ийг 2026-12-17T03:10:14Z-д нээсэн. Self-review-г **1 цаг 8 минутын** дараа (04:18:03Z) checklist-ийн дагуу хийсэн.
- AI review: diff болон checklist-ийг тусдаа AI session-д өгч, гаралтыг нь өөрчлөлгүйгээр `review-ai.md`-д хадгалсан. Олдвор бүрийг хүлээн авсан эсвэл няцаасан шийдвэрээ inline сэтгэгдлийн хариултад бичсэн.
- Засварын дараа 13 тест болж, CI ногоон гарсан (`results/mvn-verify-pr1-review-fix.txt`).

| # | Олдвор | Checklist-ийн чиглэл | Эх сурвалж | Авторын хариу |
|---|---|---|---|---|
| 1 | `multiply`: `a * b` int overflow-г чимээгүй өнгөрөөнө (`multiply(Integer.MAX_VALUE, 2)` = -2) | Зөв байдал | self-review + AI #1 | **Зассан** (145271f): `Math.multiplyExact` нь overflow үед `ArithmeticException` шиднэ |
| 2 | `divide(Integer.MIN_VALUE, -1)` overflow болж `Integer.MIN_VALUE` буцаана | Зөв байдал | self-review + AI #2 | **Зассан** (145271f): энэ тохиолдолд `ArithmeticException("int overflow")` шиднэ. Java 17 ашиглаж байгаа тул `Math.divideExact` (18+) хэрэглэх боломжгүй |
| 3 | 0-д хуваахад `ArithmeticException`-ийн оронд `IllegalArgumentException` шидэж байна | Дизайн | self-review (AI ч тэмдэглэсэн, гэхдээ алдаа гэж тооцоогүй) | **Няцаасан**: эхлэлийн кодын TODO болон даалгавар `IllegalArgumentException`-ийг шууд шаарддаг. `divideByZeroThrows` тест үүнийг бэхэлдэг |
| 4 | `Integer.MAX_VALUE` / `MIN_VALUE` хязгаарын утгын тест алга (BVA дутуу) | Тест | self-review + AI #3 | **Зассан** (145271f): `multiplyAtIntBoundary`, `multiplyOverflowThrows`, `divideMinValueByMinusOneThrows` тестүүдийг нэмсэн |

AI review-ээс Уншигдах байдал, Аюулгүй байдал, Процесс гэсэн чиглэлүүдэд олдвор гараагүй.

## Хэсэг 4 — PR #2: percentOf (улаан → улаан → ногоон)

PR: https://github.com/Eerdek/fcsa313-lab15/pull/2 (squash merge хийсэн). PR-ийн Checks түүх: **fail → fail → pass → pass**.

**1-р commit `feat: percent (deliberately bad)`.** CI улаан, Checkstyle дээр зогссон (`results/pr2-1-checkstyle.txt`):

```
[ERROR] ...Calculator.java:46:19: Name 'Percent_Of' must match pattern '^[a-z][a-zA-Z0-9]*$'. [MethodName]
[ERROR] ...Calculator.java:47:9: 'if' construct must use '{}'s. [NeedBraces]
[ERROR] ...Calculator.java:48:17: '*' is not followed by whitespace. [WhitespaceAround]
[ERROR] ...Calculator.java:48:17: '*' is not preceded with whitespace. [WhitespaceAround]
[ERROR] ...Calculator.java:48:23: '/' is not followed by whitespace. [WhitespaceAround]
[ERROR] ...Calculator.java:48:23: '/' is not preceded with whitespace. [WhitespaceAround]
[ERROR] Failed to execute goal org.apache.maven.plugins:maven-checkstyle-plugin:3.3.1:check (checkstyle-check) on project lab15-review-ci: You have 6 Checkstyle violations. -> [Help 1]
```

**2-р commit: зөвхөн хэв маягийг зассан** (`percentOf` нэр, `{}`, `a * 100.0 / b`), тест нэмээгүй. CI дахин улаан, энэ удаа JaCoCo дээр зогссон (`results/pr2-2-coverage.txt`):

```
[INFO] Tests run: 13, Failures: 0, Errors: 0, Skipped: 0
[WARNING] Rule violated for bundle lab15-review-ci: lines covered ratio is 0.75, but expected minimum is 0.80
[INFO] BUILD FAILURE
```

Заавар 0.70 гэж хүлээж байсан ч бодит утга нь **0.75** гарсан. Шалтгаан нь PR #1-ийн review-ийн дагуу `divide`-д overflow шалгалтын 2 мөр нэмэгдэж, тэр нь тестээр бүрэн хамрагдсан явдал. Тооцоо: нийт 12 мөр, үүнээс тестгүй `percentOf`-ийн 3 мөр хамрагдаагүй, 9/12 = 0.75. 80%-иас доош хэвээр тул хаалга унасан.

**3-р commit: `percentOf`-д 2 тест нэмсэн** (`percentOfBasic`, `b == 0` салааг шалгах `percentOfZeroDenominatorReturnsZero`). 15 тест, `All coverage checks have been met.`, `BUILD SUCCESS` (`results/pr2-3-green.txt`). CI ногоон.

**Self-review (PR #2):**

| # | Олдвор | Checklist-ийн чиглэл | Авторын хариу |
|---|---|---|---|
| 1 | `divide` 0-д хуваахад exception шиддэг бол `percentOf` 0 буцаадаг. Нэг класс дотор зөрүүтэй бөгөөд "0%" гэсэн жинхэнэ үр дүнтэй ялгагдахгүй | Дизайн | **Няцаасан**: даалгаварт `b == 0` үед 0 буцаахыг шууд заасан. Javadoc-ийн `@return`-д тэмдэглэсэн |
| 2 | `a * 100.0` нь double дээр бодогддог тул overflow гарахгүй байх ёстой. Гэхдээ хязгаарын утгаар тестлээгүй | Зөв байдал / Тест | **Зассан**: `percentOfAtIntBoundaryHasNoOverflow` тест нэмсэн. 16 тест, CI ногоон (`results/pr2-4-review-fix.txt`) |

**Яагаад эхний логт JaCoCo гараагүй вэ?** Maven-ий lifecycle дарааллаар ажилладаг: `validate → compile → test → package → verify`. Checkstyle-ийн `check` goal нь `validate` үе шатанд холбогдсон. Тиймээс зөрчил олдмогц build тэр дороо зогсож, `test` (Surefire) болон `verify` (JaCoCo `check`) үе шатанд огт хүрээгүй. Иймээс `pr2-1-checkstyle.txt`-д "jacoco" гэсэн мөр нэг ч байхгүй. Хаалгууд дараалсан учраас нэг засвар бүр дараагийн хаалгыг ил гаргадаг.

## Дүгнэлт

1. Review нь CI-ийн барьж чадахгүй зүйлийг олсон. Тухайлбал `multiply`/`divide`-ийн int overflow (#1, #2) болон хязгаарын утгын тест дутуу байгааг (#4) олсон.
2. Эдгээр алдаатай үед ч CI-ийн 3 хаалга бүгд **ногоон** байсан. Учир нь тестүүд буруу утгыг огт шалгаагүй, хамралт ч 80%-иас дээш байсан.
3. CI нь хүний анхаарлаас амархан алгасдаг механик зүйлсийг найдвартай барьсан. Тухайлбал 6 хэв маягийн зөрчил болон тестгүй 3 мөрийг (0.75 нь 0.80-аас бага) хүн бүрийн commit дээр ядрахгүй шалгасан.
4. Тэдний үүрэг нөхцөл болдог: CI нь "дүрэм зөрчсөн үү" гэдгийг, review нь "зөв зүйл хийж байна уу" гэдгийг шалгадаг.
5. "Жижиг PR, түргэн эргэлт" зарчим миний туршлагаар батлагдсан. PR #2 ердөө хэдэн мөр байсан тул улаан CI бүрийн шалтгаан нэг мөрөөс тодорхой харагдаж, засвар бүр нэг commit болсон.
6. Нэг цаг завсарласны дараа өөрийн PR-аа уншихад бичиж байхдаа анзаараагүй overflow-г олсон. AI review ч ижил олдвор өгсөн. Гэхдээ AI-ийн Дизайн чиглэлийн саналыг даалгаврын шаардлагатай тулгаж няцаах шаардлага гарсан.
7. Ruleset-ийн ачаар `main` руу шууд push хийх боломжгүй болсон. Энэ нь процессыг хүсэл зоригоос бус, системээр баталгаажуулдаг.
8. Курсын төслүүддээ энэ процессыг (branch → PR → CI хаалга → review → squash merge) хэрэглэнэ.

## AI ашигласан тухай (ил тод мэдэгдэл)

Энэ лабыг AI туслах **Claude Code (Anthropic)**-ийн тусламжтайгаар гүйцэтгэсэн. Үүнд:
- `multiply`/`divide`/`percentOf`-ийн код болон тестүүд;
- self-review-ийн сэтгэгдэл ба хариултууд;
- README-ийн бичвэр;
- git/gh/mvn тушаал ажиллуулах.

`review-ai.md` нь тусдаа Claude agent session-ий гаралт бөгөөд өөрчлөлгүйгээр хадгалсан.

Бүх тоо (тестийн тоо, Checkstyle-ийн зөрчил, хамралтын харьцаа, огноо) нь бодитоор ажиллуулсан `results/*` файлууд, GitHub Actions-ийн Checks болон GitHub API-гаас шууд авсан.
