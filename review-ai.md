# PR #1 — AI review-ийн гаралт

- AI: Claude (Anthropic), Claude Code-ийн тусдаа agent session. Кодыг ажиллуулаагүй, зөвхөн diff болон `review-checklist.md`-г уншсан.
- Огноо: 2026-12-17
- Оролт: `git diff main..feature/multiply-divide -- src` (PR #1-ийн анхны commit `c1bd02f`) + review-checklist.md
- Prompt: "Review the diff strictly by the 6 checklist areas. For each finding give: a number, checklist area, file + the exact code line it refers to, the problem, and a concrete suggestion. Be honest: only report things you actually believe are issues or genuine questions; also say explicitly which checklist areas have no findings."

Доорх нь AI-ийн хариулт (өөрчлөлгүй). Олдвор бүрийг хүлээн авсан эсэх шийдвэр PR #1-ийн inline сэтгэгдэл болон README-д бий.

---

# PR #1 Code Review: `Calculator.multiply` / `divide` + JUnit 5 тестүүд

**Ерөнхий дүгнэлт:** Даалгаврын шаардлагыг (TODO-д заасан) бүрэн биелүүлсэн. `b == 0` үеийн exception болон түүний мессежийг тестээр шалгасан. Тестүүд бодит утга шалгадаг, нэр нь юуг шалгаж байгаагаа ойлгомжтой хэлж байна. Жинхэнэ асуудал гэвэл зөвхөн `int`-ийн хязгаарын утга (overflow) дээр л байна.

---

## Олдворууд

### 1. Зөв байдал (Correctness): `multiply`-д overflow чимээгүй өнгөрнө
- **Файл:** `src/main/java/mn/edu/must/sqat/Calculator.java`
- **Мөр:** `return a * b;`
- **Асуудал:** `int`-ийн үржвэр хязгаараас хэтэрвэл Java алдаа өгөхгүй, утга нь эргэж ороод буруу гарна. Жишээ нь `multiply(Integer.MAX_VALUE, 2)` нь `-2` буцаана. Checklist-ийн "хамгийн их/бага утга" (BVA) шалгуурт тэнцэхгүй.
- **Санал:** `return Math.multiplyExact(a, b);` гэж бичвэл overflow үед `ArithmeticException` шидэнэ. Эсвэл `long` буцаах хэрэгтэй. Overflow-г санаатай зөвшөөрч байгаа бол Javadoc-д нь тодорхой бичих хэрэгтэй.

### 2. Зөв байдал (Correctness): `divide(Integer.MIN_VALUE, -1)` overflow болно
- **Файл:** `src/main/java/mn/edu/must/sqat/Calculator.java`
- **Мөр:** `return a / b;`
- **Асуудал:** Энэ хос бол бүхэл хуваалтад overflow үүсгэдэг цорын ганц тохиолдол. Зөв хариу нь `2147483648` боловч `int`-д багтахгүй тул `Integer.MIN_VALUE` (сөрөг тоо) чимээгүй буцаана.
- **Санал:** Тусад нь шалгах:
  ```java
  if (a == Integer.MIN_VALUE && b == -1) {
      throw new ArithmeticException("int overflow");
  }
  ```
  Java 18+ дээр `Math.divideExact(a, b)`-г ашиглаж болно. Ядаж л энэ зан төлөвийг Javadoc-д баримтжуулах хэрэгтэй.

### 3. Тестүүд (Tests): Хязгаарын утгын тест алга
- **Файл:** `src/test/java/mn/edu/must/sqat/CalculatorTest.java`
- **Мөр:** `void multiplyNegative() {` болон `void divideTruncatesTowardZero() {` (хязгаарын утгын тест энэ хоёрын дараа ч байхгүй)
- **Асуудал:** 0 болон сөрөг тоог сайн хамарсан. Харин `Integer.MAX_VALUE` / `Integer.MIN_VALUE` орсон тест ганц ч алга. Тийм болохоор #1, #2 дахь асуудлыг тестээр илрүүлэх боломжгүй байна.
- **Санал:** #1, #2-ыг хэрхэн засахаар шийдсэнээс хамааруулан тест нэмэх. Жишээ нь `assertThrows(ArithmeticException.class, () -> calc.multiply(Integer.MAX_VALUE, 2));` болон `assertThrows(ArithmeticException.class, () -> calc.divide(Integer.MIN_VALUE, -1));`. Overflow-г санаатай зөвшөөрөх бол хүлээгдэж буй утгыг нь `assertEquals`-ээр бэхлэх хэрэгтэй.

---

## Олдворгүй чиглэлүүд

- **Уншигдах байдал (Readability):** Олдвор байхгүй. Нэршил тодорхой, функц бүр нэг л ажил хийдэг, Javadoc-д `@throws` бичсэн, TODO сэтгэгдлүүдийг цэвэрлэсэн. Тестийн `@DisplayName`-үүд ойлгомжтой.
- **Аюулгүй байдал (Security):** Олдвор байхгүй. Нууц мэдээлэл байхгүй, алдааны мессеж (`"0-д хуваах боломжгүй"`) дотоод бүтцийг задруулахгүй.
- **Дизайн (Design):** Олдвор байхгүй. Шинэ методууд зөв класстаа орсон, `public` байх нь даалгаврын шаардлага. Тэмдэглэл: Java-д 0-д хуваахад ихэвчлэн `ArithmeticException` хэрэглэдэг. Гэхдээ `IllegalArgumentException` шидэхийг TODO-д шууд заасан тул үүнийг алдаа гэж тооцохгүй.
- **Процесс (Process):** Diff-ээс харахад олдвор байхгүй. PR жижиг: ойролцоогоор 55 мөр нэмэгдэж, 5 мөр хасагдсан. PR-ын тайлбар (юу + яагаад + хэрхэн тестэлсэн), commit мессежүүд, CI-ийн төлөв зэрэг нь энэ diff-д байхгүй тул шалгаж чадаагүй. Merge хийхээс өмнө CI ногоон эсэхийг заавал баталгаажуулах хэрэгтэй.
