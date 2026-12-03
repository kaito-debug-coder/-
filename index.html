<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>サポスタタイプ診断（全20問・8タイプ）</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=Noto+Sans+JP:wght@400;500;700;800&display=swap" rel="stylesheet" />
  <style>
    /* Base typography & smooth mobile-first tactile interactions */
    body {
      font-family: "Noto Sans JP", "Inter", -apple-system, BlinkMacSystemFont, sans-serif;
      background-color: #faf7f2;
      color: #1e293b;
      -webkit-tap-highlight-color: transparent;
      overflow-x: hidden;
    }

    .screen-enter {
      animation: fadeSlideUp 0.28s ease-out both;
    }

    @keyframes fadeSlideUp {
      from {
        opacity: 0;
        transform: translateY(10px);
      }
      to {
        opacity: 1;
        transform: translateY(0);
      }
    }

    .bar-animate {
      transition: width 0.65s cubic-bezier(0.22, 1, 0.36, 1);
    }

    /* Smooth horizontal scroll carousel for rank-ordered field advice cards */
    .advice-scroll-track {
      display: flex;
      gap: 0.875rem;
      overflow-x: auto;
      scroll-snap-type: x mandatory;
      scroll-behavior: smooth;
      -webkit-overflow-scrolling: touch;
      padding-bottom: 0.5rem;
      scrollbar-width: thin;
      scrollbar-color: #cbd5e1 transparent;
    }

    .advice-scroll-track::-webkit-scrollbar {
      height: 6px;
    }

    .advice-scroll-track::-webkit-scrollbar-thumb {
      background-color: #cbd5e1;
      border-radius: 9999px;
    }

    .advice-card-item {
      flex: 0 0 86%;
      scroll-snap-align: start;
    }

    @media (min-width: 640px) {
      .advice-card-item {
        flex: 0 0 66%;
      }
    }
  </style>
</head>
<body class="min-h-screen flex flex-col bg-[#faf7f2] text-slate-800">
  <!-- Sticky Header -->
  <header class="sticky top-0 z-40 bg-slate-900 text-white shadow-md border-b border-slate-800">
    <div class="max-w-2xl mx-auto px-4 py-3.5 flex items-center justify-between gap-2">
      <div class="flex items-center gap-2.5 min-w-0">
        <span class="inline-flex items-center justify-center w-8 h-8 rounded-xl bg-emerald-500/20 text-emerald-400 font-extrabold text-sm shrink-0">
          S
        </span>
        <h1 class="text-base sm:text-lg font-bold tracking-wide truncate">
          サポスタタイプ診断
        </h1>
      </div>
      <span id="header-badge" class="text-xs font-semibold px-2.5 py-1 rounded-full bg-slate-800 text-slate-300 shrink-0">
        全20問・8タイプ
      </span>
    </div>
  </header>

  <!-- Main Container -->
  <main class="flex-1 w-full max-w-2xl mx-auto px-4 py-6 sm:py-8">
    <!-- Message / Validation Banner -->
    <div id="app-message" class="hidden mb-4 rounded-2xl border border-amber-300 bg-amber-50 px-4 py-3 text-sm font-medium text-amber-900">
    </div>

    <!-- 1. Start Screen -->
    <section id="screen-start" class="screen-enter space-y-6">
      <div class="rounded-3xl bg-gradient-to-br from-slate-900 via-slate-800 to-slate-900 text-white p-6 sm:p-8 shadow-xl border border-slate-700/60">
        <div class="inline-flex items-center gap-2 px-3.5 py-1 rounded-full bg-emerald-500/15 border border-emerald-400/30 text-emerald-300 text-xs sm:text-sm font-bold mb-4">
          <span>学習塾サポートスタッフ行動傾向診断</span>
        </div>

        <h2 class="text-2xl sm:text-3xl font-extrabold tracking-tight leading-snug mb-2">
          サポスタタイプ診断
        </h2>
        <p class="text-slate-300 text-sm sm:text-base font-medium mb-5">
          atama+の進み具合や日々の見守り・声かけ・チーム連携など、教室のリアルな場面からあなたの行動傾向を映し出します。
        </p>

        <div class="flex flex-wrap items-center gap-2.5 mb-6 text-xs sm:text-sm font-semibold">
          <span class="px-3 py-1.5 rounded-xl bg-white/10 text-slate-100">全20問（約6〜10分）</span>
          <span class="px-3 py-1.5 rounded-xl bg-white/10 text-slate-100">1位：3pt / 2位：2pt / 3位：1pt</span>
        </div>

        <div class="rounded-2xl bg-white/5 border border-white/10 p-4 sm:p-5 mb-7 space-y-2 text-sm text-slate-200">
          <div class="font-bold text-white flex items-center gap-2">
            <span class="w-2 h-2 rounded-full bg-emerald-400"></span>
            <span>回答方法</span>
          </div>
          <p class="text-slate-300 leading-relaxed">
            各質問の4つの選択肢から、普段のあなたの動きに近い順に <strong class="text-white">1位・2位・3位</strong> を1つずつ選んでください（選ばなかった1つは0点になります）。
          </p>
          <p class="text-slate-300 leading-relaxed">
            選択肢をタップして順につけるか、<strong class="text-emerald-300">1位 / 2位 / 3位</strong> ボタンを押していつでも変更できます。
          </p>
        </div>

        <button
          type="button"
          id="btn-start"
          class="w-full py-4 px-6 rounded-2xl bg-emerald-500 hover:bg-emerald-400 active:scale-[0.99] text-slate-950 font-extrabold text-base sm:text-lg shadow-lg shadow-emerald-500/25 transition cursor-pointer"
        >
          診断をはじめる
        </button>
      </div>

      <!-- 8 Types Overview with Illustrative Emojis & Interactive Preview Directly Below Start Button -->
      <div class="rounded-3xl bg-white p-5 sm:p-7 shadow-md border border-stone-200/90">
        <div class="flex items-start justify-between gap-2 mb-4 pb-3 border-b border-stone-100">
          <div>
            <h3 class="text-base sm:text-lg font-extrabold text-slate-900 flex items-center gap-2">
              <span class="w-1.5 h-5 rounded-full bg-emerald-500 inline-block"></span>
              <span>8つのサポスタタイプ一覧</span>
            </h3>
            <p class="text-xs sm:text-sm text-slate-500 mt-1">
              タイプをタップすると、特徴や強み・現場でのヒントを確認できます
            </p>
          </div>
        </div>

        <div id="type-list-grid" class="grid grid-cols-2 gap-2.5 sm:gap-3 mb-4"></div>

        <!-- Compact Type Preview Card -->
        <div id="type-preview-box" class="rounded-2xl bg-stone-50 border border-stone-200 p-4 sm:p-5 transition"></div>
      </div>
    </section>

    <!-- 2. Quiz Screen -->
    <section id="screen-quiz" class="hidden">
      <!-- Progress Bar -->
      <div class="mb-4">
        <div class="flex items-center justify-between text-xs sm:text-sm font-bold text-slate-700 mb-2">
          <span id="progress-label">質問 1 / 20</span>
          <span id="progress-status" class="text-emerald-700">回答済み 0 / 20問（0%）</span>
        </div>
        <div class="w-full h-2.5 rounded-full bg-stone-200 overflow-hidden">
          <div id="progress-bar" class="h-full bg-emerald-500 rounded-full bar-animate" style="width: 0%;"></div>
        </div>
      </div>

      <!-- Question Card -->
      <div class="rounded-3xl bg-white p-5 sm:p-7 shadow-md border border-stone-200/90 mb-5">
        <div class="flex items-center justify-between gap-2 mb-3">
          <span id="q-badge" class="inline-block px-3 py-1 rounded-xl bg-slate-900 text-white text-xs font-extrabold tracking-wider">
            Q1
          </span>
          <button
            type="button"
            id="btn-clear-q"
            class="text-xs font-semibold text-slate-500 hover:text-slate-800 px-3 py-1.5 rounded-xl hover:bg-stone-100 transition cursor-pointer"
          >
            この質問をクリア
          </button>
        </div>

        <h2 id="q-title" class="text-lg sm:text-xl font-bold text-slate-900 leading-snug mb-3"></h2>

        <p class="text-xs sm:text-sm text-slate-600 bg-amber-50/70 border-l-4 border-emerald-500 rounded-r-2xl px-3.5 py-2.5 mb-5">
          4つの中から <strong class="text-slate-900">1位・2位・3位</strong> を1つずつ選んでください（未選択の1つは0点）。
        </p>

        <!-- Choices Container -->
        <div id="choices-container" class="space-y-3"></div>

        <!-- Current Rank Summary Pills -->
        <div id="rank-summary" class="mt-5 pt-4 border-t border-stone-100 flex flex-wrap items-center gap-2 text-xs font-bold"></div>
      </div>

      <!-- Navigation Buttons -->
      <div class="grid grid-cols-3 gap-3 mb-4">
        <button
          type="button"
          id="btn-prev"
          class="col-span-1 py-3.5 px-4 rounded-2xl bg-white hover:bg-stone-50 disabled:opacity-40 disabled:pointer-events-none text-slate-800 font-bold text-sm sm:text-base border border-stone-300 transition cursor-pointer"
        >
          ← 戻る
        </button>
        <button
          type="button"
          id="btn-next"
          disabled
          class="col-span-2 py-3.5 px-5 rounded-2xl bg-emerald-500 hover:bg-emerald-400 disabled:bg-stone-300 disabled:text-stone-500 disabled:pointer-events-none text-slate-950 font-extrabold text-sm sm:text-base shadow-sm transition cursor-pointer"
        >
          次へ →
        </button>
      </div>

      <div class="text-center">
        <button
          type="button"
          id="btn-open-reset"
          class="text-xs sm:text-sm font-medium text-slate-500 hover:text-slate-800 underline underline-offset-4 py-2.5 px-3 cursor-pointer"
        >
          最初からやり直す
        </button>
      </div>
    </section>

    <!-- 3. Result Screen -->
    <section id="screen-result" class="hidden space-y-5">
      <!-- Primary Type Hero -->
      <div id="result-hero" class="rounded-3xl bg-gradient-to-br from-slate-900 via-slate-800 to-slate-900 text-white p-6 sm:p-8 shadow-xl border border-slate-700/60">
      </div>

      <!-- Compact 8 Types Ranking (Initially Top 4 / 3rd-4th Place, Toggle for 5th-8th) -->
      <div class="rounded-3xl bg-white p-5 sm:p-7 shadow-md border border-stone-200/90">
        <div class="flex items-center justify-between gap-2 mb-4 pb-3 border-b border-stone-100">
          <div>
            <h3 class="text-base sm:text-lg font-extrabold text-slate-900 flex items-center gap-2">
              <span class="w-1.5 h-5 rounded-full bg-emerald-500 inline-block"></span>
              <span>タイプ別スコア・ランキング</span>
            </h3>
            <p id="ranking-subtitle" class="text-xs text-slate-500 mt-0.5">
              まずは上位4タイプ（1位〜4位）を表示中
            </p>
          </div>
          <span class="text-xs font-semibold text-slate-500 shrink-0">合計120pt</span>
        </div>

        <div id="result-ranking-top" class="space-y-3.5"></div>
        <div id="result-ranking-rest" class="hidden mt-3.5 pt-3.5 border-t border-dashed border-stone-200 space-y-3.5"></div>

        <button
          type="button"
          id="btn-toggle-rest-ranks"
          class="mt-4 w-full py-3 px-4 rounded-2xl bg-stone-100 hover:bg-stone-200 text-slate-800 text-xs sm:text-sm font-bold transition cursor-pointer flex items-center justify-center gap-1.5"
        >
          <span id="btn-toggle-rest-text">残り4タイプを表示（5位〜8位）</span>
          <span id="btn-toggle-rest-arrow" aria-hidden="true">▼</span>
        </button>
      </div>

      <!-- Rank-Ordered Horizontal Scrolling Field Advice -->
      <div id="result-insights" class="rounded-3xl bg-white p-5 sm:p-7 shadow-md border border-stone-200/90 space-y-4">
      </div>

      <!-- Answer History / Correction Always Visible From the Start -->
      <div class="rounded-3xl bg-white p-5 sm:p-7 shadow-md border border-stone-200/90">
        <div class="mb-4 pb-3 border-b border-stone-100">
          <h3 class="text-base sm:text-lg font-extrabold text-slate-900 flex items-center gap-2">
            <span class="w-1.5 h-5 rounded-full bg-emerald-500 inline-block"></span>
            <span>回答の修正（全20問の選択履歴）</span>
          </h3>
          <p class="text-xs text-slate-500 mt-1">
            各質問の「修正」をタップするとその質問へ戻って順位を変更し、結果を再集計できます
          </p>
        </div>
        <div id="review-list" class="space-y-3"></div>
      </div>

      <!-- Gentle Note & Retake -->
      <div class="rounded-2xl bg-stone-200/70 px-4 py-3 text-center text-xs sm:text-sm text-slate-600">
        この診断結果は優劣や評価を決めるものではなく、普段の現場での行動傾向を整理し、より良いチーム連携や生徒対応につなげるためのものです。
      </div>

      <button
        type="button"
        id="btn-retake"
        class="w-full py-4 px-6 rounded-2xl bg-emerald-500 hover:bg-emerald-400 active:scale-[0.99] text-slate-950 font-extrabold text-base sm:text-lg shadow-lg shadow-emerald-500/20 transition cursor-pointer"
      >
        もう一度診断する
      </button>
    </section>
  </main>

  <!-- Reset Confirmation Modal -->
  <div id="reset-modal" class="hidden fixed inset-0 z-50 bg-slate-950/60 backdrop-blur-[2px] flex items-center justify-center p-4">
    <div class="w-full max-w-sm rounded-3xl bg-white p-6 shadow-2xl border border-stone-200 screen-enter">
      <h3 class="text-lg font-extrabold text-slate-900 mb-2">最初からやり直しますか？</h3>
      <p class="text-sm text-slate-600 mb-6">
        現在の回答内容はすべてリセットされ、スタート画面に戻ります。
      </p>
      <div class="grid grid-cols-2 gap-3">
        <button
          type="button"
          id="btn-cancel-reset"
          class="py-3 px-4 rounded-xl bg-stone-100 hover:bg-stone-200 text-slate-800 font-bold text-sm transition cursor-pointer"
        >
          キャンセル
        </button>
        <button
          type="button"
          id="btn-confirm-reset"
          class="py-3 px-4 rounded-xl bg-slate-900 hover:bg-slate-800 text-white font-bold text-sm transition cursor-pointer"
        >
          やり直す
        </button>
      </div>
    </div>
  </div>

  <script>
    /**
     * 8 Support Staff Types Metadata
     */
    const TYPES = {
      Observational: {
        name: "観察・察知型",
        en: "Observational",
        emoji: "👀",
        badgeBg: "bg-sky-100 text-sky-700 border-sky-200",
        summary: "表情・声色・視線・手元の動きやatama+の進み具合など、小さな変化や違和感にいち早く気づくタイプ。",
        strength: "言葉にする前のサインや「いつもと違う」変化を見逃さず、問題が大きくなる前に気づける点。",
        watchOut: "細かい変化に気づきすぎて抱え込んだり、観察だけで留まって声かけや行動のタイミングを逃したりすること。",
        tip: "気づいた変化をメモや声かけにつなげ、必要に応じて「さっきちょっと気になったんだけど」と短く共有してみましょう。"
      },
      Analytical: {
        name: "分析・戦略型",
        en: "Analytical",
        emoji: "🔍",
        badgeBg: "bg-indigo-100 text-indigo-700 border-indigo-200",
        summary: "答案・ノート・atama+の記録や事実を整理し、原因や根拠をもとに納得感のある対応を考えるタイプ。",
        strength: "感覚だけでなく記録や解答過程・背景事実から原因を特定し、筋道立てた対応を組み立てられる点。",
        watchOut: "分析や原因究明に時間をかけすぎて、目の前の生徒の気持ちやスピード感とズレてしまうこと。",
        tip: "「原因がわかったら、まずは1つだけ試す」と決めて動くと、分析の強みが現場のスピード感に直結します。"
      },
      Relational: {
        name: "関係構築型",
        en: "Relational",
        emoji: "🤝",
        badgeBg: "bg-rose-100 text-rose-700 border-rose-200",
        summary: "相手の気持ちや事情を尊重し、安心して本音や悩みを話せる空気・信頼関係をつくるタイプ。",
        strength: "生徒が緊張を解きやすく、「この人になら話せる」と思える心理的安全性をつくれる点。",
        watchOut: "相手の気持ちや事情に寄り添うあまり、期限やルール・学習の進め方などの線引きが曖昧になりやすいこと。",
        tip: "気持ちを受け止めたあとに「じゃあ次はどう進めるか」を短い一言で添えると、安心感と前進の両立がしやすくなります。"
      },
      Coaching: {
        name: "伴走・コーチ型",
        en: "Coaching",
        emoji: "🧭",
        badgeBg: "bg-emerald-100 text-emerald-700 border-emerald-200",
        summary: "生徒の理解度や負担感に合わせて目標や課題・進め方を調整し、一緒に一歩ずつ進めるタイプ。",
        strength: "無理のない目標設定や小分けのステップで、生徒自身が「できそう」「進められた」と実感できる支援ができる点。",
        watchOut: "相手に合わせて調整し続けることで、全体の時間配分や教室のスケジュールが押してしまうこと。",
        tip: "「どこまでやるか」を決める際に「何分までならOKか」も一緒に決めると、時間の管理もしやすくなります。"
      },
      Managerial: {
        name: "管理・遂行型",
        en: "Managerial",
        emoji: "📋",
        badgeBg: "bg-slate-200 text-slate-800 border-slate-300",
        summary: "優先順位・期限・手順・時間配分・ルールを明確にし、現場の進行や業務を着実に整えるタイプ。",
        strength: "複数の生徒や業務が重なっても段取りを整理し、抜け漏れなく落ち着いて回せる点。",
        watchOut: "手順やルール・時間通りに整えることを優先しすぎて、個別の事情や柔軟な工夫が後回しになること。",
        tip: "「枠組みを整える」役割と「一人ひとりの事情に合わせて柔軟に動く」視点をセットで意識するとさらに強みを発揮できます。"
      },
      Encouraging: {
        name: "鼓舞・牽引型",
        en: "Encouraging",
        emoji: "📣",
        badgeBg: "bg-amber-100 text-amber-800 border-amber-200",
        summary: "自分から声をかけ、前向きな言葉や具体的な一歩の提案で生徒や周囲の行動を後押しするタイプ。",
        strength: "停滞している空気や迷っている気持ちを前向きに動かし、挑戦するエネルギーを生み出せる点。",
        watchOut: "前向きに引っ張ろうとする勢いが強いとき、相手がまだ気持ちを整理できていないことに気づきにくいこと。",
        tip: "背中を押す前に、相手の表情や言葉のトーンをワンクッション受け止めると、声かけがより深く届きます。"
      },
      Collaborative: {
        name: "連携・調整型",
        en: "Collaborative",
        emoji: "🧩",
        badgeBg: "bg-teal-100 text-teal-800 border-teal-200",
        summary: "スタッフ同士で情報を共有し、意見や役割・対応の認識をそろえてチーム全体を動かすタイプ。",
        strength: "引き継ぎや情報共有を丁寧に行い、スタッフ間の認識ズレや対応の抜け漏れを防げる点。",
        watchOut: "周囲との調整や確認に気を配るあまり、自分の判断で即決すべき場面で迷ってしまうこと。",
        tip: "「今は共有・相談する場面か」「今すぐ自分で決めて動く場面か」を意識すると、連携の良さがさらに活きます。"
      },
      "Improvement-oriented": {
        name: "改善・工夫型",
        en: "Improvement-oriented",
        emoji: "🛠️",
        badgeBg: "bg-purple-100 text-purple-800 border-purple-200",
        summary: "別の説明方法や課題の出し方、仕組み・対策を考え、よりよいやり方にアップデートするタイプ。",
        strength: "うまくいかないときに別の切り口や工夫をすぐ考えられ、現場のやり方を柔軟に変えられる点。",
        watchOut: "次々と新しい工夫ややり方を試したくなり、基本のルーティンや継続の定着が追いつかなくなること。",
        tip: "工夫を取り入れたら「まずは数日〜1週間続けてみて、どうだったか振り返る」と定着しやすくなります。"
      }
    };

    /**
     * 20 Field-Specific Questions (Q1-Q20 including Q18-Q20 scenarios B, D, E)
     */
    const QUESTIONS = [
      {
        id: 1,
        question: "生徒がいつもより元気がない。あなたが特に意識することは？",
        options: [
          {
            text: "机に突っ伏している、声に張りがない、挨拶が小さいなど普段との違いを捉え、「いつもと違うな」と変化に気づく",
            type: "Observational"
          },
          {
            text: "「何かあった？」「無理しなくていいよ」と声をかけ、本人の気持ちを尊重しながら安心して話せる空気をつくる",
            type: "Relational"
          },
          {
            text: "他のスタッフに「さっきからちょっと元気なさそう」と共有し、教室全体での見守りや対応の認識をそろえる",
            type: "Collaborative"
          },
          {
            text: "その日の体調や様子に合わせて、問題数を減らしたり休憩を挟んだりして学習目標や負担を調整する",
            type: "Coaching"
          }
        ]
      },
      {
        id: 2,
        question: "担当生徒の成績が伸び悩んでいる。まず大切にしたいことは？",
        options: [
          {
            text: "テストの答案やノート、atama+の学習記録・正答率を並べて見返し、「どこで・なぜつまずいているか」原因を分析する",
            type: "Analytical"
          },
          {
            text: "「まずはこの単元の基本だけ」「今日はここを終わらせよう」と本人と小さな目標を決め、前向きに取り組めるようにする",
            type: "Coaching"
          },
          {
            text: "「ここまで毎日続けてきたのはすごいよ」と努力してきた過程を言葉にして認め、自信を取り戻せるようにする",
            type: "Encouraging"
          },
          {
            text: "塾に来ている日数や自宅での勉強時間、課題の実施状況を確認し、学習のリズムや習慣を整える",
            type: "Managerial"
          }
        ]
      },
      {
        id: 3,
        question: "授業中、生徒が同じ問題で何度もつまずいている。どうする？",
        options: [
          {
            text: "鉛筆が止まる、ため息が出る、消しゴムをいじるなどのサインから「今どこで引っかかっているか」を察知する",
            type: "Observational"
          },
          {
            text: "書いた途中式や計算・解答の流れを追い、「この行の符号ミスだね」「この公式の使い方がズレているね」と論理的に分析する",
            type: "Analytical"
          },
          {
            text: "「まずは例題と同じ形だけ解いてみよう」など、本人の理解度に合わせて説明の深さや目標を調整する",
            type: "Coaching"
          },
          {
            text: "「あと10分でここまで進めて、残りで振り返ろう」と演習の進め方や時間配分を整える",
            type: "Managerial"
          }
        ]
      },
      {
        id: 4,
        question: "生徒の課題提出が続けて遅れている。どう考える？",
        options: [
          {
            text: "「部活やテストで忙しいのかな」「やり方がわからなくて後回しにしているのかな」と、提出できない背景にある本人の気持ちや事情を考える",
            type: "Relational"
          },
          {
            text: "未提出の課題と提出済みのものを整理し、「いつまでに・何を・どの順番で出すか」期限や手順を明確にする",
            type: "Managerial"
          },
          {
            text: "「このペースなら週2回で終わるね」と本人と相談しながら、無理のない提出計画を立てる",
            type: "Coaching"
          },
          {
            text: "担当スタッフ間で「今こういう進み具合になっている」と状況を共有し、フォローの抜け漏れを防ぐ",
            type: "Collaborative"
          }
        ]
      },
      {
        id: 5,
        question: "スタッフ同士で指導方針について意見が分かれた。どう動く？",
        options: [
          {
            text: "「Aさんの案は〇〇がメリットで、Bさんの案は△△が大事だよね」と双方の意見を整理し、共通認識をつくる",
            type: "Collaborative"
          },
          {
            text: "「まずはこのやり方で試してみよう」「こういう方向性で進めたい」と自分から方向性を示し、話し合いを前に進める",
            type: "Encouraging"
          },
          {
            text: "過去の指導実績や生徒の反応、データなどの根拠を確認して、納得感のある方法を考える",
            type: "Analytical"
          },
          {
            text: "「どういう意図でその考えに至ったのか」と、それぞれの考えや立場を遮らずに丁寧に聞く",
            type: "Relational"
          }
        ]
      },
      {
        id: 6,
        question: "生徒が目標を見失い、やる気をなくしている。どうする？",
        options: [
          {
            text: "「志望校や次のテストに向けて、今できる現実的なラインはどこだろう」と本人と一緒に目標を再設定する",
            type: "Coaching"
          },
          {
            text: "「絶対いけるよ」「ここまで来たんだから大丈夫」と前向きな言葉で背中を押す",
            type: "Encouraging"
          },
          {
            text: "「何がきっかけで気持ちが切れたのか」「どこに壁を感じているのか」意欲を下げている原因を考える",
            type: "Analytical"
          },
          {
            text: "勉強の話ばかりにせず、「最近どう？」「ちょっと一息つこうか」と気兼ねなく本音を話せる時間をつくる",
            type: "Relational"
          }
        ]
      },
      {
        id: 7,
        question: "授業中、複数の生徒から同時に質問された。どう対応する？",
        options: [
          {
            text: "「今すぐ詰まっている子」「解説すればすぐ解けそうな子」など緊急度や理解度を見て、回る順番を決める",
            type: "Managerial"
          },
          {
            text: "「ちょっと〇〇さんの対応をお願いできるかな？」と周囲のスタッフに状況を伝え、協力を頼む",
            type: "Collaborative"
          },
          {
            text: "「今順番に回るから、少し待っていてね！」と自分が全体に声をかけ、教室の空気や場を落ち着かせる",
            type: "Encouraging"
          },
          {
            text: "「待っている間にこの類題を先にやってみよう」「atama+の次の問題を進めておこう」と別の課題ややり方を提案する",
            type: "Improvement-oriented"
          }
        ]
      },
      {
        id: 8,
        question: "生徒が問題を間違え、落ち込んでいる。あなたなら？",
        options: [
          {
            text: "「悔しいよね」「難しかったね」とまずは気持ちを受け止め、責めずに安心させる",
            type: "Relational"
          },
          {
            text: "「どこまでは合っていて、どこから変わったかな？」と間違いの原因を一緒に確認する",
            type: "Analytical"
          },
          {
            text: "「じゃあ次はここだけ気をつけて解いてみよう」と、次にできる行動を一緒に考える",
            type: "Coaching"
          },
          {
            text: "「間違えたところが見つかったのはチャンスだよ」「また挑戦してみよう」と失敗を恐れず進めるよう励ます",
            type: "Encouraging"
          }
        ]
      },
      {
        id: 9,
        question: "生徒について気になる情報を別のスタッフから聞いた。どうする？",
        options: [
          {
            text: "普段の表情や入室時の様子、席での過ごし方と照らし合わせ、「いつもと変わりないか」「変化が出ているか」を確認する",
            type: "Observational"
          },
          {
            text: "関係するスタッフに情報を共有し、みんなが同じ前提で動けるように認識をそろえる",
            type: "Collaborative"
          },
          {
            text: "本人が話したいときにいつでも話せるよう、普段から安心して関われる関係を大切にする",
            type: "Relational"
          },
          {
            text: "「確認すべきこと」「声かけのタイミング」「注意して見るポイント」など必要な対応や整理事項をまとめる",
            type: "Managerial"
          }
        ]
      },
      {
        id: 10,
        question: "担当生徒の成績が大きく伸びた。次に考えることは？",
        options: [
          {
            text: "「どの問題集のやり方が効いたのか」「声かけやペース配分の何が変わったのか」成果につながった要因を分析する",
            type: "Analytical"
          },
          {
            text: "「結果が出たのは本当にすごいよ！」と本人の頑張りをしっかり認め、次の自信につなげる",
            type: "Encouraging"
          },
          {
            text: "「このやり方で結果が出たよ」と他のスタッフにも成功事例を共有し、教室全体に活かす",
            type: "Collaborative"
          },
          {
            text: "「この調子なら次のレベルにもいけそうだね」と、もう一段高い目標に挑戦できるよう促す",
            type: "Coaching"
          }
        ]
      },
      {
        id: 11,
        question: "指導中、予定していた説明では生徒に伝わらない。どうする？",
        options: [
          {
            text: "視線が泳ぐ、首をかしげる、問題用紙をめくらないなどの反応から、「言葉の意味か、前提の知識か、どこが伝わっていないか」を探る",
            type: "Observational"
          },
          {
            text: "「ちょっとこの説明、どう伝えたらわかりやすいかな？」と周囲のスタッフと相談し、対応を調整する",
            type: "Collaborative"
          },
          {
            text: "図を描いたり、身近な例えに変えたり、別の伝え方ややり方を試して改善策を考える",
            type: "Improvement-oriented"
          },
          {
            text: "今の理解度や状況を冷静に整理し、根拠をもとに次の説明や進め方を判断する",
            type: "Analytical"
          }
        ]
      },
      {
        id: 12,
        question: "教室のルールが守られていない場面を見た。どう対応する？",
        options: [
          {
            text: "「このルールは今の教室の状況に合っているか」「本来の目的は何だったか」を改めて考える",
            type: "Improvement-oriented"
          },
          {
            text: "頭ごなしに叱るのではなく、「何か理由があったのかな？」と相手の事情も聞きながら丁寧に伝える",
            type: "Relational"
          },
          {
            text: "「ここはこういう決まりになっているから一緒に守ろう」とルールに沿って一貫した対応をする",
            type: "Managerial"
          },
          {
            text: "自分だけで抱え込まず、周囲のスタッフにも働きかけて教室全体で改善を促す",
            type: "Encouraging"
          }
        ]
      },
      {
        id: 13,
        question: "生徒から「もう無理、勉強したくない」と言われた。どうする？",
        options: [
          {
            text: "「勉強したくない」という言葉だけで判断せず、表情や声のトーン、プリントやペンを置く様子などもよく見る",
            type: "Observational"
          },
          {
            text: "「何が一番しんどい？」「どこで嫌になっちゃった？」と、負担になっていることを本人の口から聞く",
            type: "Relational"
          },
          {
            text: "「全部じゃなくて、まずはこの2問だけにしてみよう」と、今できる範囲まで課題や目標を調整する",
            type: "Coaching"
          },
          {
            text: "「まずは問題文を一緒に声に出して読んでみよう」など、最初に取り組む一歩を具体的に提案する",
            type: "Encouraging"
          }
        ]
      },
      {
        id: 14,
        question: "勤務中、引き継ぎ内容と実際の生徒の状況が違っていた。どうする？",
        options: [
          {
            text: "引き継ぎメモだけでなく、生徒の今の表情やatama+の進み具合、手元の様子を見て現状を改めて把握する",
            type: "Observational"
          },
          {
            text: "前の担当者や近くにいる関係者に連絡・確認し、食い違いの背景を確かめる",
            type: "Collaborative"
          },
          {
            text: "「今の状態ならこっちの進め方が合っているな」と、実際の状況に合わせて対応の進め方を組み直す",
            type: "Improvement-oriented"
          },
          {
            text: "集めた事実や必要な情報を整理してから、落ち着いて対応を決める",
            type: "Analytical"
          }
        ]
      },
      {
        id: 15,
        question: "急な欠勤や予定変更で、教室の運営に影響が出そう。どう動く？",
        options: [
          {
            text: "責任者や関係スタッフにすぐ連絡し、誰がどの席や業務を見るか役割を調整する",
            type: "Collaborative"
          },
          {
            text: "今すぐ回さないと困る業務から優先順位をつけ、現場が慌ただしくなりすぎないよう落ち着かせる",
            type: "Managerial"
          },
          {
            text: "「今こういう状況なので、ここを手伝ってもらえると助かります」と周囲に声をかけ、協力して乗り切る",
            type: "Encouraging"
          },
          {
            text: "落ち着いたあとで、「次同じことが起きたらどう動くか」仕組みや対策を考える",
            type: "Improvement-oriented"
          }
        ]
      },
      {
        id: 16,
        question: "生徒がいつもより集中できず、学習が進んでいない。どうする？",
        options: [
          {
            text: "集中が切れるタイミングや、キョロキョロする・手が止まるなどの様子を観察し、波のパターンを掴む",
            type: "Observational"
          },
          {
            text: "「最近ちょっと集中しづらそうだけど、何か気になっていることある？」と本人に聞いてみる",
            type: "Relational"
          },
          {
            text: "「10問まとめてじゃなくて、3問ずつ区切っていこう」と課題を小分けにして取り組みやすくする",
            type: "Coaching"
          },
          {
            text: "「タイマーを使って15分集中しよう」と時間を区切り、進行を管理する",
            type: "Managerial"
          }
        ]
      },
      {
        id: 17,
        question: "複数の生徒を担当する時間帯。あなたが特に意識することは？",
        options: [
          {
            text: "今見ている生徒たちの進捗や待ち状況、優先度を頭の中で整理する",
            type: "Managerial"
          },
          {
            text: "自分から声をかけないと止まってしまいそうな生徒や、忙しそうなスタッフに自分から声をかける",
            type: "Encouraging"
          },
          {
            text: "スタッフ同士で「今〇〇さんを見てるよ」「次はこっちお願い」と状況を共有し、対応を分担する",
            type: "Collaborative"
          },
          {
            text: "「この子にはじっくり説明、この子はテンポ重視」と、一人ひとりに合った進め方を考える",
            type: "Coaching"
          }
        ]
      },
      {
        id: 18,
        question: "テスト直前なのに「全然間に合わない気がする」と焦っている生徒。どう関わる？",
        options: [
          {
            text: "「どこまで終わっていて、あと何が残っているか」を一緒に書き出し、やる順番を整理する",
            type: "Managerial"
          },
          {
            text: "「今からできることに絞れば大丈夫」と現実的なラインを一緒に決め、焦りを和らげる",
            type: "Coaching"
          },
          {
            text: "「ここまで積み重ねてきたんだからいけるよ」と声をかけ、前向きな気持ちを引き出す",
            type: "Encouraging"
          },
          {
            text: "焦りで手が止まっている様子や表情の変化を見逃さず、声かけのタイミングを測る",
            type: "Observational"
          }
        ]
      },
      {
        id: 19,
        question: "複数人を見ているとき、一人の生徒に長めの相談・解説が必要になった。どうする？",
        options: [
          {
            text: "「ちょっと待っていてね」と他の生徒や周囲に声をかけ、全体の流れが止まらないよう調整する",
            type: "Managerial"
          },
          {
            text: "近くのスタッフに「このあと少し見てもらえる？」と状況を共有し、手分けして回る",
            type: "Collaborative"
          },
          {
            text: "「まずはここだけ先にやっておこう」と短いステップを渡し、自分で進められる形にする",
            type: "Improvement-oriented"
          },
          {
            text: "相談している生徒の表情や息づかいを見て、長引かせず要点に絞る",
            type: "Observational"
          }
        ]
      },
      {
        id: 20,
        question: "教室全体の雰囲気や動きが少しダレてきた時間帯。どう動く？",
        options: [
          {
            text: "自分から明るい声やテンポのいい声かけをして、教室全体の空気を引き締める・盛り上げる",
            type: "Encouraging"
          },
          {
            text: "机を回る順番や声かけの頻度を変え、停滞している流れを動かす工夫をする",
            type: "Improvement-oriented"
          },
          {
            text: "他のスタッフと目配せや一言で状況を共有し、動きが重なったり抜けたりしないよう整える",
            type: "Collaborative"
          },
          {
            text: "生徒たちの姿勢や表情、atama+の進み具合を見て、疲れが出ているサインを掴む",
            type: "Observational"
          }
        ]
      }
    ];

    // Rank point weights: 1st = 3pt, 2nd = 2pt, 3rd = 1pt, unselected = 0pt
    const RANK_POINTS = { 1: 3, 2: 2, 3: 1 };

    // Application State
    let currentIndex = 0;
    let answers = [];
    let selectedPreviewTypeKey = "Observational";
    let showAllRanks = false;

    function createEmptyAnswers() {
      return QUESTIONS.map(() => ({ 1: null, 2: null, 3: null }));
    }

    function showMessage(msg) {
      const box = document.getElementById("app-message");
      if (!msg) {
        box.classList.add("hidden");
        box.textContent = "";
        return;
      }
      box.textContent = msg;
      box.classList.remove("hidden");
    }

    function switchScreen(targetId) {
      const screens = ["screen-start", "screen-quiz", "screen-result"];
      screens.forEach((id) => {
        const el = document.getElementById(id);
        if (id === targetId) {
          el.classList.remove("hidden");
          el.classList.remove("screen-enter");
          void el.offsetWidth;
          el.classList.add("screen-enter");
        } else {
          el.classList.add("hidden");
        }
      });

      const headerBadge = document.getElementById("header-badge");
      if (targetId === "screen-start") {
        headerBadge.textContent = "全20問・8タイプ";
      } else if (targetId === "screen-quiz") {
        headerBadge.textContent = `Q${currentIndex + 1} / ${QUESTIONS.length}`;
      } else if (targetId === "screen-result") {
        headerBadge.textContent = "診断結果";
      }

      window.scrollTo({ top: 0, behavior: "smooth" });
    }

    /**
     * Renders the 8 types list with emoji badges on the start screen
     * and updates the preview card when tapped.
     */
    function renderStartTypeList() {
      const gridEl = document.getElementById("type-list-grid");
      const previewEl = document.getElementById("type-preview-box");
      if (!gridEl || !previewEl) return;

      gridEl.innerHTML = "";

      Object.keys(TYPES).forEach((typeKey) => {
        const t = TYPES[typeKey];
        const isSelected = selectedPreviewTypeKey === typeKey;

        const btn = document.createElement("button");
        btn.type = "button";
        btn.className = `w-full text-left rounded-2xl border p-3 sm:p-3.5 transition cursor-pointer flex items-center gap-2.5 sm:gap-3 ${
          isSelected
            ? "bg-emerald-50/90 border-emerald-500 ring-2 ring-emerald-400/50 shadow-sm"
            : "bg-stone-50/80 hover:bg-stone-100 border-stone-200"
        }`;

        btn.innerHTML = `
          <span class="inline-flex items-center justify-center w-10 h-10 rounded-xl border text-xl shrink-0 ${t.badgeBg}" aria-hidden="true">
            ${t.emoji}
          </span>
          <div class="min-w-0">
            <div class="text-xs sm:text-sm font-extrabold text-slate-900 truncate">${t.name}</div>
            <div class="text-[11px] font-medium text-slate-500 truncate">${t.en}</div>
          </div>
        `;

        btn.addEventListener("click", () => {
          selectedPreviewTypeKey = typeKey;
          renderStartTypeList();
        });

        gridEl.appendChild(btn);
      });

      const activeType = TYPES[selectedPreviewTypeKey] || TYPES.Observational;
      previewEl.innerHTML = `
        <div class="flex items-center justify-between gap-2 mb-2.5">
          <div class="flex items-center gap-2.5 min-w-0">
            <span class="inline-flex items-center justify-center w-9 h-9 rounded-xl border text-lg shrink-0 ${activeType.badgeBg}" aria-hidden="true">
              ${activeType.emoji}
            </span>
            <div class="min-w-0">
              <div class="text-sm sm:text-base font-extrabold text-slate-900 truncate">${activeType.name}</div>
              <div class="text-[11px] font-semibold text-slate-500 truncate">${activeType.en}</div>
            </div>
          </div>
          <span class="text-[11px] font-bold px-2.5 py-1 rounded-full bg-emerald-100 text-emerald-800 shrink-0">
            タイププレビュー
          </span>
        </div>
        <p class="text-xs sm:text-sm text-slate-700 leading-relaxed mb-3">
          ${activeType.summary}
        </p>
        <div class="rounded-xl bg-white border border-stone-200/90 p-3 space-y-2 text-xs sm:text-sm">
          <div>
            <div class="font-bold text-emerald-800">強み・発揮されやすい場面</div>
            <p class="text-slate-600 leading-relaxed">${activeType.strength}</p>
          </div>
          <div class="pt-1.5 border-t border-stone-100">
            <div class="font-bold text-slate-800">現場でのヒント</div>
            <p class="text-slate-600 leading-relaxed">${activeType.tip}</p>
          </div>
        </div>
      `;
    }

    function getAssignedRank(qAns, optIdx) {
      for (const r of [1, 2, 3]) {
        if (qAns[r] === optIdx) return r;
      }
      return null;
    }

    function isQuestionComplete(qAns) {
      return qAns[1] !== null && qAns[2] !== null && qAns[3] !== null;
    }

    function assignRankToOption(optIdx, rank) {
      try {
        showMessage("");
        const qAns = answers[currentIndex];
        const currentRankOfOpt = getAssignedRank(qAns, optIdx);

        if (currentRankOfOpt === rank) {
          qAns[rank] = null;
        } else {
          if (currentRankOfOpt !== null) {
            qAns[currentRankOfOpt] = null;
          }
          qAns[rank] = optIdx;
        }

        renderQuiz();
      } catch (err) {
        showMessage("順位の更新中に問題が発生しました。もう一度お試しください。");
      }
    }

    function handleChoiceCardTap(optIdx) {
      try {
        showMessage("");
        const qAns = answers[currentIndex];
        const existingRank = getAssignedRank(qAns, optIdx);

        if (existingRank !== null) {
          qAns[existingRank] = null;
          renderQuiz();
          return;
        }

        const nextRank = [1, 2, 3].find((r) => qAns[r] === null);
        if (nextRank) {
          qAns[nextRank] = optIdx;
          renderQuiz();
        }
      } catch (err) {
        showMessage("選択の処理中に問題が発生しました。");
      }
    }

    function clearCurrentQuestion() {
      answers[currentIndex] = { 1: null, 2: null, 3: null };
      showMessage("");
      renderQuiz();
    }

    function renderQuiz() {
      const qData = QUESTIONS[currentIndex];
      const qAns = answers[currentIndex];
      const total = QUESTIONS.length;

      const completedCount = answers.filter(isQuestionComplete).length;
      const progressPct = Math.round((completedCount / total) * 100);

      document.getElementById("header-badge").textContent = `Q${currentIndex + 1} / ${total}`;
      document.getElementById("progress-label").textContent = `質問 ${currentIndex + 1} / ${total}`;
      document.getElementById("progress-status").textContent = `回答済み ${completedCount} / ${total}問（${progressPct}%）`;
      document.getElementById("progress-bar").style.width = `${progressPct}%`;

      document.getElementById("q-badge").textContent = `Q${qData.id}`;
      document.getElementById("q-title").textContent = qData.question;

      const choicesEl = document.getElementById("choices-container");
      choicesEl.innerHTML = "";

      const rankStyles = {
        1: {
          card: "border-amber-400 bg-amber-50/80 ring-2 ring-amber-300/60",
          badge: "bg-amber-500 text-white",
          label: "1位（3pt）",
          btnActive: "bg-amber-500 text-white border-amber-500 shadow-sm"
        },
        2: {
          card: "border-slate-700 bg-stone-50 ring-2 ring-slate-300/70",
          badge: "bg-slate-800 text-white",
          label: "2位（2pt）",
          btnActive: "bg-slate-800 text-white border-slate-800 shadow-sm"
        },
        3: {
          card: "border-orange-400 bg-orange-50/70 ring-2 ring-orange-200/70",
          badge: "bg-orange-600 text-white",
          label: "3位（1pt）",
          btnActive: "bg-orange-600 text-white border-orange-600 shadow-sm"
        }
      };

      qData.options.forEach((opt, optIdx) => {
        const assigned = getAssignedRank(qAns, optIdx);
        const cardEl = document.createElement("div");
        cardEl.className = `rounded-2xl border p-4 transition ${
          assigned ? rankStyles[assigned].card : "border-stone-200 bg-white hover:border-stone-300"
        }`;

        const topRow = document.createElement("div");
        topRow.className = "cursor-pointer select-none";
        topRow.addEventListener("click", () => handleChoiceCardTap(optIdx));

        const badgeRow = document.createElement("div");
        badgeRow.className = "flex items-center justify-between gap-2 mb-1.5";

        const numTag = document.createElement("span");
        numTag.className = "text-xs font-extrabold text-slate-400";
        numTag.textContent = `選択肢 ${optIdx + 1}`;
        badgeRow.appendChild(numTag);

        if (assigned) {
          const rankTag = document.createElement("span");
          rankTag.className = `text-xs font-extrabold px-2.5 py-0.5 rounded-full ${rankStyles[assigned].badge}`;
          rankTag.textContent = rankStyles[assigned].label;
          badgeRow.appendChild(rankTag);
        } else {
          const hintTag = document.createElement("span");
          hintTag.className = "text-[11px] font-medium text-slate-400";
          hintTag.textContent = "タップで順位割当";
          badgeRow.appendChild(hintTag);
        }

        const textEl = document.createElement("p");
        textEl.className = "text-sm sm:text-[15px] font-semibold text-slate-800 leading-relaxed mb-3.5";
        textEl.textContent = opt.text;

        topRow.appendChild(badgeRow);
        topRow.appendChild(textEl);

        const btnRow = document.createElement("div");
        btnRow.className = "grid grid-cols-3 gap-2";

        [1, 2, 3].forEach((rk) => {
          const isSelected = assigned === rk;
          const btn = document.createElement("button");
          btn.type = "button";
          btn.className = `py-2.5 px-2 rounded-xl border text-xs sm:text-sm font-bold transition cursor-pointer ${
            isSelected
              ? rankStyles[rk].btnActive
              : "bg-stone-50 hover:bg-stone-100 text-slate-600 border-stone-200"
          }`;
          btn.textContent = `${rk}位`;
          btn.addEventListener("click", (e) => {
            e.stopPropagation();
            assignRankToOption(optIdx, rk);
          });
          btnRow.appendChild(btn);
        });

        cardEl.appendChild(topRow);
        cardEl.appendChild(btnRow);
        choicesEl.appendChild(cardEl);
      });

      const summaryEl = document.getElementById("rank-summary");
      summaryEl.innerHTML = "";
      [1, 2, 3].forEach((rk) => {
        const chosenIdx = qAns[rk];
        const pill = document.createElement("span");
        if (chosenIdx !== null) {
          pill.className = `px-3 py-1 rounded-full ${rankStyles[rk].badge}`;
          pill.textContent = `${rk}位：選択肢${chosenIdx + 1}`;
        } else {
          pill.className = "px-3 py-1 rounded-full bg-stone-100 text-slate-400";
          pill.textContent = `${rk}位：未選択`;
        }
        summaryEl.appendChild(pill);
      });

      const btnPrev = document.getElementById("btn-prev");
      const btnNext = document.getElementById("btn-next");
      btnPrev.disabled = currentIndex === 0;

      const complete = isQuestionComplete(qAns);
      btnNext.disabled = !complete;
      btnNext.textContent = currentIndex === total - 1 ? "診断結果を見る →" : "次へ →";
    }

    /**
     * Calculates scores (1st=3, 2nd=2, 3rd=1, unselected=0), first-place tie-breaker,
     * and exact-sum 100% percentages.
     */
    function calculateResults() {
      const scores = {};
      const firstPlaceCounts = {};
      Object.keys(TYPES).forEach((key) => {
        scores[key] = 0;
        firstPlaceCounts[key] = 0;
      });

      QUESTIONS.forEach((qData, qIdx) => {
        const qAns = answers[qIdx];
        [1, 2, 3].forEach((rk) => {
          const optIdx = qAns[rk];
          if (optIdx !== null && qData.options[optIdx]) {
            const typeKey = qData.options[optIdx].type;
            scores[typeKey] += RANK_POINTS[rk];
            if (rk === 1) {
              firstPlaceCounts[typeKey] += 1;
            }
          }
        });
      });

      const totalPoints = Object.values(scores).reduce((acc, v) => acc + v, 0);

      let floorSum = 0;
      const entries = Object.keys(TYPES).map((typeKey) => {
        const score = scores[typeKey];
        const firstCount = firstPlaceCounts[typeKey];
        const exactPct = totalPoints > 0 ? (score / totalPoints) * 100 : 0;
        const pct = Math.floor(exactPct);
        const remainder = exactPct - pct;
        floorSum += pct;
        return {
          key: typeKey,
          ...TYPES[typeKey],
          score,
          firstCount,
          pct,
          remainder
        };
      });

      if (totalPoints > 0) {
        const diff = 100 - floorSum;
        const byRemainder = [...entries].sort((a, b) => b.remainder - a.remainder);
        for (let i = 0; i < diff; i++) {
          byRemainder[i % byRemainder.length].pct += 1;
        }
      }

      entries.sort((a, b) => {
        if (b.score !== a.score) return b.score - a.score;
        if (b.firstCount !== a.firstCount) return b.firstCount - a.firstCount;
        return b.pct - a.pct;
      });

      let rank = 1;
      entries.forEach((item, idx) => {
        if (idx > 0 && item.score < entries[idx - 1].score) {
          rank = idx + 1;
        }
        item.rank = rank;
      });

      return { entries, totalPoints };
    }

    function buildRankingRowElement(item) {
      const isFirst = item.rank === 1;
      const rankBadgeClass =
        item.rank === 1
          ? "bg-emerald-500 text-slate-950"
          : item.rank === 2
          ? "bg-slate-800 text-white"
          : item.rank === 3
          ? "bg-amber-600 text-white"
          : item.rank === 4
          ? "bg-slate-600 text-white"
          : "bg-stone-200 text-slate-700";

      const barColorClass = isFirst
        ? "bg-emerald-500"
        : item.rank <= 4
        ? "bg-slate-700"
        : "bg-slate-400";

      const row = document.createElement("div");
      row.className = "pb-3.5 border-b border-stone-100 last:border-b-0 last:pb-0";
      row.innerHTML = `
        <div class="flex items-center justify-between gap-2 mb-1.5">
          <div class="flex items-center gap-2 min-w-0">
            <span class="inline-flex items-center justify-center w-6 h-6 rounded-lg text-xs font-extrabold shrink-0 ${rankBadgeClass}">
              ${item.rank}
            </span>
            <span class="text-base shrink-0" aria-hidden="true">${item.emoji}</span>
            <span class="font-bold text-sm sm:text-base text-slate-900 truncate">${item.name}</span>
            <span class="hidden sm:inline text-xs text-slate-400">(${item.en})</span>
          </div>
          <div class="text-right shrink-0">
            <span class="font-extrabold text-sm sm:text-base ${isFirst ? "text-emerald-700" : "text-slate-800"}">
              ${item.pct}%
            </span>
            <span class="text-xs font-semibold text-slate-500 ml-1.5">${item.score}pt</span>
          </div>
        </div>
        <div class="w-full h-2.5 rounded-full bg-stone-100 overflow-hidden mb-1.5">
          <div class="h-full rounded-full ${barColorClass} bar-animate" style="width: ${item.pct}%;"></div>
        </div>
        <p class="text-xs text-slate-600 leading-relaxed">${item.summary}</p>
      `;
      return row;
    }

    function syncRestRankingVisibility() {
      const restEl = document.getElementById("result-ranking-rest");
      const textEl = document.getElementById("btn-toggle-rest-text");
      const arrowEl = document.getElementById("btn-toggle-rest-arrow");
      const subtitleEl = document.getElementById("ranking-subtitle");

      if (showAllRanks) {
        restEl.classList.remove("hidden");
        textEl.textContent = "5位〜8位を隠す";
        arrowEl.textContent = "▲";
        subtitleEl.textContent = "全8タイプ（1位〜8位）を表示中";
      } else {
        restEl.classList.add("hidden");
        textEl.textContent = "残り4タイプを表示（5位〜8位）";
        arrowEl.textContent = "▼";
        subtitleEl.textContent = "まずは上位4タイプ（1位〜4位）を表示中";
      }
    }

    /**
     * Renders rank-ordered field advice cards inside a horizontally scrollable container.
     */
    function renderRankOrderedAdvice(entries, totalPoints) {
      const insightsEl = document.getElementById("result-insights");

      const cardsHtml = entries
        .map((item, idx) => {
          const rankLabel =
            item.rank === 1
              ? "第1位（メイン）"
              : `第${item.rank}位`;
          const badgeStyle =
            item.rank === 1
              ? "bg-emerald-500 text-slate-950"
              : item.rank <= 3
              ? "bg-slate-800 text-white"
              : "bg-stone-200 text-slate-700";

          return `
            <article class="advice-card-item rounded-2xl bg-stone-50/90 border border-stone-200 p-4 sm:p-5 flex flex-col justify-between space-y-3.5" data-advice-index="${idx}">
              <div class="space-y-3">
                <div class="flex items-center justify-between gap-2">
                  <span class="inline-flex items-center px-2.5 py-1 rounded-full text-[11px] font-extrabold ${badgeStyle}">
                    ${rankLabel}
                  </span>
                  <span class="text-xs font-extrabold text-slate-600">
                    ${item.score}pt（${item.pct}%）
                  </span>
                </div>

                <div class="flex items-center gap-2.5">
                  <span class="inline-flex items-center justify-center w-10 h-10 rounded-xl border text-xl shrink-0 ${item.badgeBg}" aria-hidden="true">
                    ${item.emoji}
                  </span>
                  <div class="min-w-0">
                    <h4 class="text-sm sm:text-base font-extrabold text-slate-900 truncate">${item.name}</h4>
                    <p class="text-[11px] font-medium text-slate-500 truncate">${item.en}</p>
                  </div>
                </div>

                <div class="rounded-xl bg-emerald-50/80 border border-emerald-200/70 p-3">
                  <div class="text-[11px] font-extrabold text-emerald-800 mb-1">
                    強み・発揮されやすい場面
                  </div>
                  <p class="text-xs sm:text-sm text-slate-700 leading-relaxed">${item.strength}</p>
                </div>

                <div class="rounded-xl bg-amber-50/80 border border-amber-200/70 p-3">
                  <div class="text-[11px] font-extrabold text-amber-800 mb-1">
                    気をつけたいポイント
                  </div>
                  <p class="text-xs sm:text-sm text-slate-700 leading-relaxed">${item.watchOut}</p>
                </div>

                <div class="rounded-xl bg-white border border-stone-200/90 p-3">
                  <div class="text-[11px] font-extrabold text-slate-800 mb-1">
                    現場でのアドバイス・実践ヒント
                  </div>
                  <p class="text-xs sm:text-sm text-slate-700 leading-relaxed">${item.tip}</p>
                </div>
              </div>

              <div class="pt-2 border-t border-stone-200/70 flex items-center justify-between text-[11px] text-slate-500">
                <span>${idx + 1} / ${entries.length} 位順</span>
                <span>横スクロールで次へ →</span>
              </div>
            </article>
          `;
        })
        .join("");

      const indicatorDotsHtml = entries
        .map(
          (item, idx) => `
          <button
            type="button"
            class="advice-dot-btn px-2.5 py-1 rounded-full text-[11px] font-bold transition cursor-pointer ${
              idx === 0
                ? "bg-emerald-500 text-slate-950"
                : "bg-stone-100 text-slate-600 hover:bg-stone-200"
            }"
            data-target-index="${idx}"
            aria-label="${idx + 1}番目：${item.name}のアドバイスへスクロール"
          >
            ${item.rank}位 ${item.emoji}
          </button>
        `
        )
        .join("");

      insightsEl.innerHTML = `
        <div class="flex items-start justify-between gap-2 pb-3 border-b border-stone-100">
          <div>
            <h3 class="text-base sm:text-lg font-extrabold text-slate-900 flex items-center gap-2">
              <span class="w-1.5 h-5 rounded-full bg-emerald-500 inline-block"></span>
              <span>現場でのアドバイス（ランキング順）</span>
            </h3>
            <p class="text-xs text-slate-500 mt-0.5">
              1位から順に横スクロールで各タイプの強みと現場アドバイスを確認できます
            </p>
          </div>
          <span class="text-[11px] font-bold text-slate-500 shrink-0">合計${totalPoints}pt</span>
        </div>

        <div id="advice-rank-pills" class="flex items-center gap-1.5 overflow-x-auto pb-1">
          ${indicatorDotsHtml}
        </div>

        <div id="advice-scroll-track" class="advice-scroll-track" role="region" aria-label="ランキング順 現場でのアドバイス 横スクロール">
          ${cardsHtml}
        </div>
      `;

      const track = document.getElementById("advice-scroll-track");
      const pillButtons = Array.from(insightsEl.querySelectorAll(".advice-dot-btn"));
      const cardEls = Array.from(track.querySelectorAll(".advice-card-item"));

      const updateActivePill = (activeIdx) => {
        pillButtons.forEach((btn, i) => {
          if (i === activeIdx) {
            btn.className =
              "advice-dot-btn px-2.5 py-1 rounded-full text-[11px] font-bold transition cursor-pointer shrink-0 bg-emerald-500 text-slate-950";
          } else {
            btn.className =
              "advice-dot-btn px-2.5 py-1 rounded-full text-[11px] font-bold transition cursor-pointer shrink-0 bg-stone-100 text-slate-600 hover:bg-stone-200 shrink-0";
          }
        });
      };

      pillButtons.forEach((btn, idx) => {
        btn.addEventListener("click", () => {
          const targetCard = cardEls[idx];
          if (targetCard) {
            targetCard.scrollIntoView({ behavior: "smooth", inline: "start", block: "nearest" });
            updateActivePill(idx);
          }
        });
      });

      track.addEventListener(
        "scroll",
        () => {
          if (!cardEls.length) return;
          const trackLeft = track.getBoundingClientRect().left;
          let closestIdx = 0;
          let minDist = Infinity;
          cardEls.forEach((card, idx) => {
            const dist = Math.abs(card.getBoundingClientRect().left - trackLeft);
            if (dist < minDist) {
              minDist = dist;
              closestIdx = idx;
            }
          });
          updateActivePill(closestIdx);
        },
        { passive: true }
      );
    }

    function renderResults() {
      try {
        const { entries, totalPoints } = calculateResults();
        const topScore = entries[0].score;
        const topTypes = entries.filter((item) => item.score === topScore);

        const heroEl = document.getElementById("result-hero");
        if (topTypes.length === 1) {
          const primary = topTypes[0];
          heroEl.innerHTML = `
            <div class="inline-block px-3.5 py-1 rounded-full bg-emerald-500 text-slate-950 text-xs font-extrabold mb-3">
              あなたのメインタイプ（第1位）
            </div>
            <div class="flex items-center gap-3 mb-2">
              <span class="inline-flex items-center justify-center w-12 h-12 rounded-2xl bg-white/10 text-2xl shrink-0" aria-hidden="true">
                ${primary.emoji}
              </span>
              <div>
                <h2 class="text-2xl sm:text-3xl font-extrabold tracking-tight">
                  ${primary.name}
                </h2>
                <p class="text-xs sm:text-sm font-semibold text-emerald-300">
                  ${primary.en} ／ ${primary.score}pt（構成比 ${primary.pct}%）
                </p>
              </div>
            </div>
            <p class="text-sm sm:text-base text-slate-200 leading-relaxed bg-white/10 rounded-2xl p-4 mt-3">
              ${primary.summary}
            </p>
          `;
        } else {
          const titleList = topTypes.map((t) => `${t.emoji} ${t.name}`).join(" × ");
          const detailBlocks = topTypes
            .map(
              (t) => `
              <div class="rounded-xl bg-white/10 p-3.5">
                <div class="font-bold text-white text-sm sm:text-base mb-1">
                  ${t.emoji} ${t.name}（${t.score}pt / ${t.pct}%）
                </div>
                <p class="text-xs sm:text-sm text-slate-200 leading-relaxed">${t.summary}</p>
              </div>
            `
            )
            .join("");

          heroEl.innerHTML = `
            <div class="inline-block px-3.5 py-1 rounded-full bg-emerald-500 text-slate-950 text-xs font-extrabold mb-3">
              あなたのメインタイプ（同率第1位・${topScore}pt）
            </div>
            <h2 class="text-lg sm:text-2xl font-extrabold tracking-tight mb-4">
              ${titleList}
            </h2>
            <div class="space-y-2.5">${detailBlocks}</div>
          `;
        }

        // Render Top 4 (1st-4th) and Rest (5th-8th) separately for compact space saving
        const topListEl = document.getElementById("result-ranking-top");
        const restListEl = document.getElementById("result-ranking-rest");
        topListEl.innerHTML = "";
        restListEl.innerHTML = "";

        entries.slice(0, 4).forEach((item) => {
          topListEl.appendChild(buildRankingRowElement(item));
        });

        entries.slice(4).forEach((item) => {
          restListEl.appendChild(buildRankingRowElement(item));
        });

        syncRestRankingVisibility();

        // Render rank-ordered horizontal scrolling field advice cards
        renderRankOrderedAdvice(entries, totalPoints);

        // Render answer correction list immediately visible on the results screen
        renderAnswerReview();
      } catch (err) {
        showMessage("結果の集計表示中に問題が発生しました。");
      }
    }

    function renderAnswerReview() {
      const reviewList = document.getElementById("review-list");
      reviewList.innerHTML = "";

      QUESTIONS.forEach((qData, qIdx) => {
        const qAns = answers[qIdx];
        const block = document.createElement("div");
        block.className = "rounded-2xl bg-stone-50 border border-stone-200/80 p-3.5 text-xs sm:text-sm";

        const topBar = document.createElement("div");
        topBar.className = "flex items-start justify-between gap-2 mb-2";

        const qHeader = document.createElement("div");
        qHeader.className = "font-bold text-slate-900";
        qHeader.textContent = `Q${qData.id}. ${qData.question}`;

        const editBtn = document.createElement("button");
        editBtn.type = "button";
        editBtn.className = "text-xs font-bold text-emerald-700 hover:text-emerald-800 bg-emerald-50 hover:bg-emerald-100 px-3 py-1.5 rounded-xl shrink-0 transition cursor-pointer";
        editBtn.textContent = "修正";
        editBtn.addEventListener("click", () => {
          currentIndex = qIdx;
          showMessage("");
          renderQuiz();
          switchScreen("screen-quiz");
        });

        topBar.appendChild(qHeader);
        topBar.appendChild(editBtn);
        block.appendChild(topBar);

        const rankLabels = { 1: "1位(3pt)", 2: "2位(2pt)", 3: "3位(1pt)" };
        const rankColors = {
          1: "text-amber-700 font-bold",
          2: "text-slate-800 font-bold",
          3: "text-orange-700 font-bold"
        };

        [1, 2, 3].forEach((rk) => {
          const optIdx = qAns[rk];
          const line = document.createElement("div");
          line.className = "flex items-start gap-2 mt-1 leading-relaxed";

          const tag = document.createElement("span");
          tag.className = `shrink-0 ${rankColors[rk]}`;
          tag.textContent = `${rankLabels[rk]}：`;

          const detail = document.createElement("span");
          detail.className = "text-slate-700";
          if (optIdx !== null && qData.options[optIdx]) {
            const opt = qData.options[optIdx];
            const tInfo = TYPES[opt.type];
            detail.textContent = `${opt.text} [${tInfo.emoji} ${tInfo.name}]`;
          } else {
            detail.textContent = "未選択";
          }

          line.appendChild(tag);
          line.appendChild(detail);
          block.appendChild(line);
        });

        reviewList.appendChild(block);
      });
    }

    function startDiagnosis() {
      currentIndex = 0;
      answers = createEmptyAnswers();
      showAllRanks = false;
      showMessage("");
      renderQuiz();
      switchScreen("screen-quiz");
    }

    // Event Listeners
    document.getElementById("btn-start").addEventListener("click", startDiagnosis);
    document.getElementById("btn-clear-q").addEventListener("click", clearCurrentQuestion);

    document.getElementById("btn-toggle-rest-ranks").addEventListener("click", () => {
      showAllRanks = !showAllRanks;
      syncRestRankingVisibility();
    });

    document.getElementById("btn-prev").addEventListener("click", () => {
      if (currentIndex > 0) {
        currentIndex -= 1;
        showMessage("");
        renderQuiz();
        window.scrollTo({ top: 0, behavior: "smooth" });
      }
    });

    document.getElementById("btn-next").addEventListener("click", () => {
      const qAns = answers[currentIndex];
      if (!isQuestionComplete(qAns)) {
        showMessage("1位・2位・3位をすべて選択してから進んでください。");
        return;
      }
      showMessage("");
      if (currentIndex < QUESTIONS.length - 1) {
        currentIndex += 1;
        renderQuiz();
        window.scrollTo({ top: 0, behavior: "smooth" });
      } else {
        showAllRanks = false;
        renderResults();
        switchScreen("screen-result");
      }
    });

    const resetModal = document.getElementById("reset-modal");
    document.getElementById("btn-open-reset").addEventListener("click", () => {
      resetModal.classList.remove("hidden");
    });

    document.getElementById("btn-cancel-reset").addEventListener("click", () => {
      resetModal.classList.add("hidden");
    });

    document.getElementById("btn-confirm-reset").addEventListener("click", () => {
      resetModal.classList.add("hidden");
      currentIndex = 0;
      answers = createEmptyAnswers();
      showAllRanks = false;
      showMessage("");
      switchScreen("screen-start");
    });

    document.getElementById("btn-retake").addEventListener("click", startDiagnosis);

    // Initialize state & start screen type overview
    answers = createEmptyAnswers();
    renderStartTypeList();
  </script>
</body>
</html>