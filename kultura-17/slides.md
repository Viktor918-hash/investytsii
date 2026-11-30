---
theme: seriph
title: "Культура першої половини XVII ст."
info: Історія України, 8 клас. §17 і §19 (підручник В. Власова, 2025)
colorSchema: dark
layout: center
class: cover-k
transition: slide-up
mdc: true
fonts:
  sans: Montserrat
  serif: Philosopher,Ruslan Display
---

<div class="dust">
  <i style="left:6%;animation-duration:9s;animation-delay:0s"></i>
  <i style="left:14%;animation-duration:12s;animation-delay:2s"></i>
  <i style="left:23%;animation-duration:8s;animation-delay:4s"></i>
  <i style="left:31%;animation-duration:11s;animation-delay:1s"></i>
  <i style="left:42%;animation-duration:10s;animation-delay:3s"></i>
  <i style="left:55%;animation-duration:13s;animation-delay:.5s"></i>
  <i style="left:63%;animation-duration:9s;animation-delay:5s"></i>
  <i style="left:72%;animation-duration:12s;animation-delay:2.5s"></i>
  <i style="left:81%;animation-duration:8s;animation-delay:1.5s"></i>
  <i style="left:90%;animation-duration:11s;animation-delay:3.5s"></i>
  <i style="left:96%;animation-duration:10s;animation-delay:6s"></i>
</div>

<div class="kicker">Історія України · 8 клас</div>

<div class="big">Культура першої<br>половини XVII ст.</div>

<div class="sub">Замки й храми · Петро Могила · Києво-Могилянська академія</div>

<div class="strip">
  <img src="./images/khotyn.jpg">
  <img src="./images/boim.jpg">
  <img src="./images/mohyla.jpg">
  <img src="./images/pidhirtsi.jpg">
  <img src="./images/uspenska.jpg">
</div>

<!--
§17 «Участь українського козацтва в суспільному житті першої половини XVII ст.» і §19 «Культура першої половини XVII ст.».
-->

---

# 🗺️ Маршрут нашої подорожі

<div class="road"></div>

<div class="route">
  <div v-click class="stop"><div class="pin"><img src="./images/khotyn.jpg"></div><b>Хотин</b><span>фортеця і битва 1621 р.</span></div>
  <div v-click class="stop"><div class="pin"><img src="./images/mohyla.jpg"></div><b>Київ</b><span>Петро Могила</span></div>
  <div v-click class="stop"><div class="pin"><img src="./images/spas-berestove.jpg"></div><b>Київ</b><span>Могилянська академія</span></div>
  <div v-click class="stop"><div class="pin"><img src="./images/zbarazh.jpg"></div><b>Збараж і Підгірці</b><span>замки-палаци</span></div>
  <div v-click class="stop"><div class="pin"><img src="./images/boim.jpg"></div><b>Львів</b><span>храми і каплиці</span></div>
  <div v-click class="stop"><div class="pin"><img src="./images/mamai.jpg"></div><b>Мистецтво</b><span>портрети, ікони, думи</span></div>
</div>

<div v-click class="nmt-line mt-10" style="max-width:620px;margin-left:auto;margin-right:auto">
  <span class="tag">НМТ</span> Золота печатка на фото означає, що пам'ятка є в переліку зображень, які треба впізнавати на НМТ
</div>

---
layout: center
class: section-k
transition: fade
---

<div class="num">I</div>
<div class="ttl">Хотинська фортеця</div>
<div class="hint">Де козаки врятували Європу 1621 року ⚔️</div>

---

# 🏰 Хотинська фортеця

<div class="grid grid-cols-[1.35fr_1fr] gap-7">
<div>
<Photo name="khotyn" h="330px" nmt="1" caption="Хотинська фортеця на березі Дністра. Сучасна світлина" remote="https://commons.wikimedia.org/wiki/Special:FilePath/73-250-0001_Khotyn_Fortress_RB_24.jpg?width=1600" />
</div>
<div>

<v-clicks>

- 📍 Стоїть на високому березі **Дністра** (нині Чернівецька обл.)
- 🧱 Кам'яні мури й вежі будували впродовж **XIII–XVI ст.**
- ⚔️ 1620 р. Польща захопила Хотин, і саме тут 1621 р. сталася **Хотинська битва**

</v-clicks>

<div v-click class="nmt-line">
<span class="tag">НМТ</span> «Хотинська фортеця. ХІІІ–XVI ст.» є в переліку фортифікаційних споруд для НМТ
</div>

</div>
</div>

---

# ⚔️ Хотинська битва 1621 р.

<div class="grid grid-cols-[1.3fr_1fr] gap-6">
<div>
<Photo name="khotyn-battle" h="250px" caption="Битва під Хотином. Художник П. Снаєрс. Середина XVII ст." />

<div class="grid grid-cols-3 gap-3 mt-4 text-center">
  <div class="card"><div class="big-num"><CountUp :to="45000" /></div><div class="lbl">козаків</div></div>
  <div class="card"><div class="big-num"><CountUp :to="160000" /></div><div class="lbl">турецько-татарське військо</div></div>
  <div class="card"><div class="big-num"><CountUp :to="9" :ms="900" /></div><div class="lbl">штурмів відбили козаки</div></div>
</div>
</div>
<div>
<Photo name="sahaidachnyi" h="230px" nmt="1" fit="contain" :kb="false" caption="Гетьман Петро Конашевич-Сагайдачний. Гравюра з «Віршів на жалісний погреб…», 1622 р." />

<div v-click class="card mt-3">
Козаки на чолі з <b>Сагайдачним</b> врятували польсько-литовське військо від поразки. Після битви гетьман помер від поранення.
</div>
</div>
</div>

<!--
Цікавий факт із підручника: за участь у війні козак отримав 1,5 злотого, а польський жовнір — 20 злотих.
Гравюра з «Віршів…» — перший кінний портрет в українському мистецтві і теж є в переліку НМТ.
-->

---
layout: center
class: section-k
transition: fade
---

<div class="num">II</div>
<div class="ttl">Петро Могила</div>
<div class="hint">Митрополит, який змінив освіту і церкву 📜</div>

---

# 👤 Хто такий Петро Могила?

<div class="grid grid-cols-[0.8fr_1.2fr] gap-8">
<div>
<Photo name="mohyla" h="340px" fit="contain" :kb="false" caption="Портрет Петра Могили. Невідомий художник. XVIII ст." />
</div>
<div class="tl mt-2">
  <div v-click><b>1596</b> — народився в сім'ї молдовського господаря Симеона Могили</div>
  <div v-click><b>1607</b> — після загибелі батька родина переїхала, і Україна стала його батьківщиною</div>
  <div v-click><b>Освіта</b> — Львівська братська школа і Замойська академія</div>
  <div v-click><b>1620–1621</b> — воював під Цецорою і <b>Хотином</b></div>
  <div v-click><b>1627</b> — архимандрит Києво-Печерської лаври</div>
  <div v-click><b>1632–1647</b> — митрополит Київський</div>
</div>
</div>

---

# ✨ Що зробив Петро Могила?

<div class="grid grid-cols-[1fr_1fr_0.9fr] gap-4">
<div v-click class="card"><span class="ic">⛪</span><h3>Навів лад у церкві</h3>Постійний нагляд за духовенством, недільні проповіді, обмежив втручання магнатів у церковні справи</div>
<div v-click class="card"><span class="ic">📖</span><h3>Книги</h3>Лаврська друкарня стала головним центром книговидання. «Православне ісповідання віри», «Требник» (1646)</div>
<Photo v-click name="mohyla-fresco" h="150px" caption="Фреска з портретом Петра Могили, церква Спаса на Берестові" />
<div v-click class="card"><span class="ic">🗣️</span><h3>Українська мова</h3>Запровадив у богослужінні українську мову замість церковнослов'янської</div>
<div v-click class="card"><span class="ic">🏛️</span><h3>Відновив святині</h3>Софійський собор, церкву Спаса на Берестові, Видубицький монастир; дослідив руїни Десятинної церкви</div>
<Photo v-click name="spas-berestove" h="150px" caption="Церква Спаса на Берестові в Києві" />
</div>

<div v-click class="nmt-line">
<span class="tag">ГОЛОВНЕ</span><span>Найважливішою справою життя Могила вважав <b>академію</b> і заповів їй більшу частину майна та бібліотеку з <b>2131</b> книги</span>
</div>

---

# 🎓 Як постала Києво-Могилянська академія?

<div class="merge mt-4">
  <div v-click class="school card">
    <div class="yr">1615</div>
    <h3>Київська братська школа</h3>
    при <b>Богоявленському братстві</b><br>
    <span class="small">Фундаторка — <b>Галшка Гулевичівна</b>, перший ректор — <b>Йов Борецький</b>. До братства вступив Сагайдачний з усім Військом Запорозьким</span>
  </div>
  <div v-click class="plus">+</div>
  <div v-click class="school card">
    <div class="yr">1631</div>
    <h3>Лаврська школа</h3>
    при <b>Києво-Печерській лаврі</b><br>
    <span class="small">Заснована восени 1631 р. за сприяння <b>Петра Могили</b></span>
  </div>
  <div v-click class="arrow-down">⬇</div>
  <div v-click class="result">
    <div class="yr">1632</div>
    Школи <b>об'єдналися</b>: у вересні 1632 р. запрацювала <b>Київська (Києво-Могилянська) колегія</b>, згодом — <b>академія</b>
  </div>
</div>

<!--
Важливо: об'єдналися не два братства, а братська школа (Богоявленського братства) і Лаврська школа Петра Могили.
-->

---

# 📚 Як навчалися в академії?

<div class="grid grid-cols-4 gap-4 text-center mt-2">
  <div class="card"><div class="big-num"><CountUp :to="12" :ms="900" /></div><div class="lbl">років тривав повний курс</div></div>
  <div class="card"><div class="big-num"><CountUp :to="8" :ms="900" /></div><div class="lbl">класів</div></div>
  <div class="card"><div class="big-num">30+</div><div class="lbl">предметів</div></div>
  <div class="card"><div class="big-num"><CountUp :to="5" :ms="900" /></div><div class="lbl">мов вивчали</div></div>
</div>

<div class="grid grid-cols-2 gap-6 mt-5">
<div>

<v-clicks>

- 🗣️ Мови: **староукраїнська, церковнослов'янська, грецька, латинська, польська**
- 🧮 Основа навчання: **«сім вільних наук»**
- 🇪🇺 Вищі науки викладали **латиною**, як у Європі
- 🌍 Навчалася молодь з України та інших країн Східної Європи

</v-clicks>

</div>
<div>

<v-clicks>

- 🎭 Студенти започаткували **шкільну драму**
- 🪆 Вони ж були першими авторами **вертепу** — лялькового театру, де головний герой — **Запорожець**
- 🏫 Від **1991 р.** академія знову працює як університет «Києво-Могилянська академія»

</v-clicks>

</div>
</div>

---
layout: center
class: section-k
transition: fade
---

<div class="num">III</div>
<div class="ttl">Архітектура</div>
<div class="hint">Замки стають палацами, а храми — кам'яними 🏛️</div>

---

# 🧭 Що нового в архітектурі?

<div class="grid grid-cols-[1fr_1.15fr] gap-6">
<div>

<div v-click class="card mb-3"><span class="ic">⭐</span><h3>Бастіони</h3>Невисокі п'ятикутні вежі винесли вперед за стіни, щоб обстрілювати ворога вздовж мурів</div>
<div v-click class="card mb-3"><span class="ic">🏰</span><h3>Замок → палац</h3>Магнати хочуть не лише захисту, а й розкоші: з'являються <b>оборонні палаци</b></div>
<div v-click class="card mb-3"><span class="ic">⛪</span><h3>Камінь і бароко</h3>Більше мурованих храмів, перші споруди в стилі <b>бароко</b></div>

</div>
<div>
<Photo name="zhovkva" h="250px" caption="Панорама Жовкви XVII ст. (реконструкція) — місто-фортеця з бастіонами" />
<div v-click class="small mt-3 muted">Нові міста-фортеці: <b>Жовква, Броди, Станіслав</b> (Івано-Франківськ). Укріпленнями Бродів керував <b>Гійом Левассер де Боплан</b>.</div>
</div>
</div>

---

# 🏰 Збаразький замок

<div class="grid grid-cols-[1.4fr_0.8fr] gap-6">
<div>
<Photo name="zbarazh" h="300px" caption="Збаразький замок (Тернопільщина). Сучасна світлина" />
<div class="mt-3">
  <span class="fact">⏳ близько 1620 р.</span>
  <span class="fact">⭐ 4 бастіони</span>
  <span class="fact">🌊 рів ≈ 40 м завширшки</span>
  <span class="fact">🏛️ двоповерховий палац усередині</span>
</div>
</div>
<div>
<Photo v-click name="zbarazkyi" h="280px" fit="contain" :kb="false" nmt="1" caption="Портрет князя Криштофа Збаразького. 1622–1627 рр." />
<div v-click class="small mt-2">Будувати замок почав <b>Криштоф Збаразький</b>, добудовував його брат Юрій. Портрет князя — найраніший збережений парадний портрет на повний зріст.</div>
</div>
</div>

---

# 👑 Замок у Підгірцях

<div class="grid grid-cols-[1.4fr_0.9fr] gap-6">
<div>
<Photo name="pidhirtsi" h="280px" nmt="1" caption="Замок у Підгірцях (Львівська обл.). Сучасна світлина" />
<div class="mt-3">
  <span class="fact">📅 1635–1640 рр.</span>
  <span class="fact">👤 для гетьмана Станіслава Конецпольського</span>
  <span class="fact">📐 проєкт — Г. Л. де Боплан</span>
  <span class="fact">🔨 будівництво — Андреа дель Аква</span>
</div>
</div>
<div>
<Photo v-click name="pidhirtsi-plan" h="190px" fit="contain" :kb="false" caption="План замку (реконструкція): палац + бастіони" />
<div v-click class="card mt-3">
Найдовершеніший зразок палацової архітектури XVII ст. Поєднує <b>ренесансний палац</b> і <b>бастіонні укріплення</b>. Це <b>оборонний палац</b> для відпочинку магната.
</div>
</div>
</div>

<div v-click class="nmt-line">
<span class="tag">НМТ</span> «Замок у Підгірцях (Львівська обл.). 1635–1640 роки»
</div>

---

# ⛪ Каплиця Боїмів у Львові

<div class="grid grid-cols-[1.25fr_0.6fr_0.85fr] gap-4">
<Photo name="boim" h="300px" nmt="1" caption="Каплиця Боїмів. Сучасна світлина" />
<Photo v-click name="boim-petro" h="300px" caption="Святий Петро на фасаді" />
<Photo v-click name="boim-dome" h="300px" caption="Склепіння каплиці" />
</div>

<div class="grid grid-cols-2 gap-5 mt-4">
<div v-click class="card">🕯️ Родинна усипальня на замовлення львівського купця <b>Георгія Боїма</b>. Збудована у <b>1609–1617 рр.</b> (у підручнику — 1615 р.)</div>
<div v-click class="card">🌿 Яскравий <b>ренесанс</b>: різьблення з біблійними сюжетами, портретами, виноградними гронами й квітами аканта</div>
</div>

---

# 🔔 Ансамбль Успенської церкви у Львові

<div class="grid grid-cols-[0.7fr_0.85fr_1.2fr] gap-5">
<Photo name="uspenska" h="330px" fit="cover" nmt="1" caption="Успенська церква з вежею Корнякта" />
<Photo v-click name="tryokh-sviatyteliv" h="330px" caption="Каплиця Трьох Святителів" />
<div>

<div v-click class="card mb-3"><h3>⛪ Церква Успіння</h3><b>1591–1629 рр.</b> Будувало Львівське Успенське братство</div>
<div v-click class="card mb-3"><h3>🗼 Вежа Корнякта</h3><b>1573–1578 рр.</b> Дзвіниця заввишки 65 м</div>
<div v-click class="card mb-3"><h3>✝️ Каплиця Трьох Святителів</h3><b>1578 р.</b></div>
<div v-click class="small">🎨 Ікони для іконостасу церкви малювали <b>Федір Сенькович</b> і <b>Микола Петрахнович</b></div>

</div>
</div>

<div v-click class="nmt-line">
<span class="tag">НМТ</span> Увесь ансамбль є в переліку: церква Успіння, вежа Корнякта, каплиця Трьох Святителів
</div>

---

# ⛪ Перше бароко і храми-фортеці

<div class="grid grid-cols-2 gap-7">
<div>
<Photo name="jesuit" h="270px" caption="Костел єзуїтів (нині гарнізонний храм Петра і Павла) у Львові" />
<div v-click class="card mt-3">🇮🇹 <b>1610–1630 рр.</b>, архітектор <b>Джакомо Бріано</b>. Найвідоміша споруда <b>раннього бароко</b> в Україні, збудована за зразком римської церкви Іль-Джезу</div>
</div>
<div>
<Photo name="mezhyrich" h="270px" caption="Троїцький монастир у с. Межиріч (Рівненська обл.)" />
<div v-click class="card mt-3">🛡️ Монастир став справжньою <b>фортецею</b> з мурами й вежами-бастіонами. Оборонними були й <b>П'ятницька церква</b> у Львові та муровані синагоги</div>
</div>
</div>

<div v-click class="small mt-3 muted">А ще: у Луцьку 1632 р. почали зводити Хрестовоздвиженську церкву, а запорожці возили в походи <b>похідні церкви-намети</b> з полотна.</div>

---
layout: center
class: section-k
transition: fade
---

<div class="num">IV</div>
<div class="ttl">Мистецтво</div>
<div class="hint">Портрети, ікони, гравюри і думи 🎨</div>

---

# 🎨 Портрети та ікони

<div class="grid grid-cols-5 gap-3">
<Photo name="red-coat" h="200px" caption="«Невідомий у червоній шубі»" />
<Photo name="danylovych" h="200px" caption="Портрет Яна Даниловича" />
<Photo name="langysh" h="200px" caption="Портрет Варвари Лангиш. М. Петрахнович, бл. 1635 р." />
<Photo name="pilate" h="200px" caption="«Христос перед Пілатом». М. Петрахнович" />
<Photo name="mykolai" h="200px" caption="Святий Миколай з церкви Миколая Набережного (Київ)" />
</div>

<div class="grid grid-cols-3 gap-4 mt-4">
<div v-click class="card">🖼️ <b>Портрет</b> став модним серед знаті: у замку в Заславі 1622 р. було майже <b>100</b> полотен</div>
<div v-click class="card">🪵 <b>Різьблені іконостаси</b>: перлини — П'ятницької та Успенської церков у Львові</div>
<div v-click class="card">📗 <b>«Анфологіон»</b> (1619) — перша багато ілюстрована українська книга: <b>29</b> ілюстрацій</div>
</div>

---

# 🎻 Думи і кобзарі

<div class="grid grid-cols-[1fr_0.7fr] gap-8">
<div>

<v-clicks>

- 🎶 **Думи** — героїчні пісні про важливі події, які напівспівали-напівпромовляли під **бандуру, кобзу чи ліру**
- ⛓️ «**Самійло Кішка**» — дума про повстання бранців на турецькій галері. Історики знайшли документи, що це **справжня історія**!
- 🧭 Інші думи: «Маруся Богуславка», «Втеча трьох братів з города Азова»
- 🕊️ **Кобзарі** вільно ходили через кордони й приносили в Україну звістки про полонених

</v-clicks>

</div>
<div>
<Photo name="mamai" h="330px" fit="contain" :kb="false" caption="Народна картина «Козак Мамай». XVIII ст." />
</div>
</div>

---

# 🏆 Тренування до НМТ: впізнай!

<div class="small muted mb-3">Натисни на картку, щоб перевірити себе</div>

<div class="grid grid-cols-4 gap-4">
<FlipCard name="khotyn" title="Хотинська фортеця" date="ХІІІ–XVI ст." where="Чернівецька обл." />
<FlipCard name="pidhirtsi" title="Замок у Підгірцях" date="1635–1640" where="Львівська обл." />
<FlipCard name="boim" title="Каплиця Боїмів" date="1609–1617" where="Львів" />
<FlipCard name="uspenska" title="Успенська церква і вежа Корнякта" date="1591–1629 · 1573–1578" where="Львів" />
<FlipCard name="tryokh-sviatyteliv" title="Каплиця Трьох Святителів" date="1578" where="Львів" />
<FlipCard name="sahaidachnyi" title="Портрет П. Конашевича-Сагайдачного з «Віршів на жалісний погреб…»" date="1622" />
<FlipCard name="zbarazkyi" title="Портрет князя Криштофа Збаразького" date="після 1622" />
<FlipCard name="mohyla" title="Петро Могила, митрополит Київський" date="1596–1647" />
</div>

---

# 🎯 Бліц-вікторина

<div class="quiz-k">
<div><b>1. Хто очолював козаків у Хотинській битві 1621 р.?</b>
<div v-click class="ans">→ Петро Конашевич-Сагайдачний</div></div>
<div><b>2. Які дві школи об'єдналися 1632 р. в Києво-Могилянську колегію?</b>
<div v-click class="ans">→ Київська братська школа (1615) і Лаврська школа (1631)</div></div>
<div><b>3. Для кого збудували замок у Підгірцях і хто його спроєктував?</b>
<div v-click class="ans">→ Для гетьмана С. Конецпольського; проєкт — Г. Л. де Боплан</div></div>
<div><b>4. Яка пам'ятка Львова — родинна усипальня купця, шедевр ренесансного різьблення?</b>
<div v-click class="ans">→ Каплиця Боїмів</div></div>
<div><b>5. Хто був головним героєм вертепу?</b>
<div v-click class="ans">→ Запорожець 🪆</div></div>
</div>

---
layout: center
class: text-center
---

# 🏁 Підсумок

<div class="grid grid-cols-3 gap-5 mt-4 text-left">
<div v-click class="card"><span class="ic">🎓</span><h3>Освіта</h3>Завдяки Петру Могилі постала Києво-Могилянська колегія — вища школа, куди їхала вчитися молодь з усієї Східної Європи</div>
<div v-click class="card"><span class="ic">🏰</span><h3>Архітектура</h3>Бастіони, оборонні палаци (Збараж, Підгірці), ренесанс (каплиця Боїмів) і перше бароко</div>
<div v-click class="card"><span class="ic">🎨</span><h3>Мистецтво</h3>Парадні портрети, різьблені іконостаси, гравюри, думи та вертеп</div>
</div>

<div v-click class="nmt-line mt-8" style="max-width:720px;margin-left:auto;margin-right:auto">
<span class="tag">ДЗ</span> Обери одну пам'ятку з уроку й зроби про неї «туристичну листівку»: фото, дата, де розташована, чим цікава
</div>

<div class="small muted mt-6">За матеріалами підручника «Історія України» для 8 класу (В. Власов, 2025), §16–17, §19 · Перелік візуальних об'єктів НМТ</div>
