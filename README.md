<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover">
    <title>SSAT Upper Level Synonym Test — Words 1–500</title>
    <!-- PWA / Home Screen App Meta Tags -->
    <meta name="theme-color" content="#4f46e5">
    <meta name="apple-mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-status-bar-style" content="default">
    <meta name="apple-mobile-web-app-title" content="SSAT Vocab">
    <meta name="mobile-web-app-capable" content="yes">
    <link rel="icon" href="data:image/svg+xml,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'><rect width='100' height='100' rx='22' fill='%234f46e5'/><text x='50' y='64' font-family='Arial,sans-serif' font-size='44' font-weight='bold' text-anchor='middle' fill='white'>SV</text></svg>">
    <link rel="apple-touch-icon" href="data:image/svg+xml,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'><rect width='100' height='100' rx='22' fill='%234f46e5'/><text x='50' y='64' font-family='Arial,sans-serif' font-size='44' font-weight='bold' text-anchor='middle' fill='white'>SV</text></svg>">
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Newsreader:opsz,wght@6..72,600;6..72,700&display=swap" rel="stylesheet">
    <style>
        /* Fallback base styles & strict SVG sizing so icons never blow up if Tailwind CDN is slow/blocked */
        *, *::before, *::after { box-sizing: border-box; }
        body {
            margin: 0;
            font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
            background-color: #f8fafc;
            color: #0f172a;
            line-height: 1.5;
        }
        .font-serif { font-family: 'Newsreader', Georgia, serif; }
        .hidden { display: none !important; }
        svg { width: 1rem; height: 1rem; flex-shrink: 0; }
        svg.w-3 { width: 0.75rem; height: 0.75rem; }
        svg.w-3\.5 { width: 0.875rem; height: 0.875rem; }
        svg.w-4 { width: 1rem; height: 1rem; }
        svg.w-5 { width: 1.25rem; height: 1.25rem; }
        svg.w-6 { width: 1.5rem; height: 1.5rem; }
        svg.w-8 { width: 2rem; height: 2rem; }
        ::-webkit-scrollbar { width: 8px; height: 8px; }
        ::-webkit-scrollbar-track { background: #f1f5f9; }
        ::-webkit-scrollbar-thumb { background: #cbd5e1; border-radius: 9999px; }
        ::-webkit-scrollbar-thumb:hover { background: #94a3b8; }
        @keyframes pulseHighlight {
            0% { box-shadow: 0 0 0 0 rgba(79, 70, 229, 0.35); }
            70% { box-shadow: 0 0 0 10px rgba(79, 70, 229, 0); }
            100% { box-shadow: 0 0 0 0 rgba(79, 70, 229, 0); }
        }
        .card-active {
            animation: pulseHighlight 1.2s ease-out;
            border-color: #6366f1 !important;
        }
    </style>
</head>
<body class="bg-slate-50 text-slate-900 min-h-screen flex flex-col antialiased selection:bg-indigo-100 selection:text-indigo-900">

    <!-- Sticky Header & Live Control Bar -->
    <header class="sticky top-0 z-30 bg-white/95 backdrop-blur border-b border-slate-200 shadow-sm">
        <div class="max-w-5xl mx-auto px-4 sm:px-6 py-3">
            <div class="flex flex-col md:flex-row md:items-center md:justify-between gap-3">
                <!-- Title & Subtitle -->
                <div class="flex items-center justify-between">
                    <div>
                        <div class="flex items-center gap-2">
                            <span class="inline-flex items-center px-2.5 py-0.5 rounded-full text-xs font-semibold bg-indigo-50 text-indigo-700 border border-indigo-200">
                                SSAT Upper Level
                            </span>
                            <span id="lessonBadge" class="text-xs font-medium text-slate-500">All Lessons (Words 1–500)</span>
                        </div>
                        <h1 class="text-lg sm:text-xl font-bold text-slate-900 tracking-tight mt-0.5">
                            Synonym Mastery Practice Test
                        </h1>
                    </div>

                    <!-- Mobile Missed Bank + Reset Buttons -->
                    <div class="flex md:hidden items-center gap-1.5">
                        <button type="button" onclick="openMissedModal()" class="inline-flex items-center gap-1 px-2.5 py-2 text-xs font-semibold text-rose-700 bg-rose-50 hover:bg-rose-100 border border-rose-200 rounded-xl transition cursor-pointer">
                            <span>Missed</span>
                            <span id="missedCountMobile" class="px-1.5 py-0.5 text-[11px] bg-rose-600 text-white rounded-full">0</span>
                        </button>
                        <button type="button" onclick="openResetModal()" class="inline-flex items-center gap-1.5 px-3 py-2 text-xs font-semibold text-slate-700 bg-slate-100 hover:bg-slate-200 rounded-xl transition cursor-pointer">
                            <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M4 4v5h.582m15.356 2A8.001 8.001 0 004.582 9m0 0H9m11 11v-5h-.581m0 0a8.003 8.003 0 01-15.357-2m15.357 2H15"/></svg>
                            Shuffle
                        </button>
                    </div>
                </div>

                <!-- Controls: Lesson Select, Mode Switch (Instant / Exam / Missed), & Shuffle -->
                <div class="flex flex-wrap items-center gap-2 sm:gap-2.5">
                    <select id="lessonSelect" onchange="changeLesson(this.value)" aria-label="Select Lesson" class="px-3 py-1.5 text-xs font-semibold bg-slate-100 hover:bg-slate-200/70 text-slate-800 rounded-xl border border-slate-200/80 focus:outline-none focus:ring-2 focus:ring-indigo-500 cursor-pointer">
                        <option value="all">All Lessons (1–500)</option>
                        <option value="1">Lesson 1 (1–25)</option>
                        <option value="2">Lesson 2 (26–50)</option>
                        <option value="3">Lesson 3 (51–75)</option>
                        <option value="4">Lesson 4 (76–100)</option>
                        <option value="5">Lesson 5 (101–125)</option>
                        <option value="6">Lesson 6 (126–150)</option>
                        <option value="7">Lesson 7 (151–175)</option>
                        <option value="8">Lesson 8 (176–200)</option>
                        <option value="9">Lesson 9 (201–225)</option>
                        <option value="10">Lesson 10 (226–250)</option>
                        <option value="11">Lesson 11 (251–275)</option>
                        <option value="12">Lesson 12 (276–300)</option>
                        <option value="13">Lesson 13 (301–325)</option>
                        <option value="14">Lesson 14 (326–350)</option>
                        <option value="15">Lesson 15 (351–375)</option>
                        <option value="16">Lesson 16 (376–400)</option>
                        <option value="17">Lesson 17 (401–425)</option>
                        <option value="18">Lesson 18 (426–450)</option>
                        <option value="19">Lesson 19 (451–475)</option>
                        <option value="20">Lesson 20 (476–500)</option>
                    </select>

                    <!-- Mode Toggle: Instant Feedback | Exam Mode | Missed -->
                    <div class="inline-flex items-center rounded-xl bg-slate-100 p-1 border border-slate-200/80" role="group" aria-label="Practice Mode">
                        <button type="button" id="btnModeInstant" onclick="setMode('instant')" class="px-3 py-1.5 text-xs font-semibold rounded-lg transition bg-white text-indigo-700 shadow-sm cursor-pointer">
                            Instant Feedback
                        </button>
                        <button type="button" id="btnModeExam" onclick="setMode('exam')" class="px-3 py-1.5 text-xs font-semibold rounded-lg transition text-slate-600 hover:text-slate-900 cursor-pointer">
                            Exam Mode
                        </button>
                        <button type="button" id="btnModeMissed" onclick="setMode('missed')" class="inline-flex items-center gap-1.5 px-3 py-1.5 text-xs font-semibold rounded-lg transition text-slate-600 hover:text-rose-700 cursor-pointer" title="View, study & quiz words you got wrong">
                            <span>Missed</span>
                            <span id="missedCountBadge" class="px-1.5 py-0.2 text-[11px] font-bold bg-rose-600 text-white rounded-full">0</span>
                        </button>
                    </div>

                    <!-- Desktop Shuffle & Reset Button -->
                    <button type="button" onclick="openResetModal()" class="hidden md:inline-flex items-center gap-1.5 px-3.5 py-2 text-xs font-semibold text-slate-700 bg-slate-100 hover:bg-slate-200 rounded-xl transition cursor-pointer" title="Shuffle order & generate new choices">
                        <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M4 4v5h.582m15.356 2A8.001 8.001 0 004.582 9m0 0H9m11 11v-5h-.581m0 0a8.003 8.003 0 01-15.357-2m15.357 2H15"/></svg>
                        Shuffle & Reset
                    </button>
                </div>
            </div>

            <!-- Progress Stats & Filter Bar -->
            <div class="mt-3 pt-2.5 border-t border-slate-100 flex flex-col sm:flex-row sm:items-center justify-between gap-2.5">
                <div class="flex items-center gap-4 text-xs font-medium">
                    <div class="flex items-center gap-1.5">
                        <span class="text-slate-500">Answered:</span>
                        <span id="statAnswered" class="font-bold text-slate-900">0 / 500</span>
                    </div>
                    <div class="flex items-center gap-1.5">
                        <span class="text-slate-500">Score:</span>
                        <span id="statScore" class="font-bold text-emerald-600">0</span>
                    </div>
                    <div class="flex items-center gap-1.5">
                        <span class="text-slate-500">Accuracy:</span>
                        <span id="statAccuracy" class="font-bold text-indigo-600">—</span>
                    </div>
                </div>

                <!-- Filter Pills & Continue Missed -->
                <div class="flex flex-wrap items-center gap-1.5">
                    <button type="button" id="btnContinueMissed" onclick="continueMissedQuestions()" class="hidden px-2.5 py-1 text-xs font-semibold rounded-lg bg-amber-500 hover:bg-amber-600 text-white shadow-sm transition cursor-pointer">
                        Continue Missed (<span id="missedQueueCount">0</span>)
                    </button>
                    <button type="button" onclick="setFilter('all')" id="filterAll" class="px-2.5 py-1 text-xs font-semibold rounded-lg bg-slate-800 text-white transition cursor-pointer">
                        All
                    </button>
                    <button type="button" onclick="setFilter('unanswered')" id="filterUnanswered" class="px-2.5 py-1 text-xs font-semibold rounded-lg bg-slate-100 text-slate-600 hover:bg-slate-200 transition cursor-pointer">
                        Unanswered
                    </button>
                    <button type="button" onclick="setFilter('missed')" id="filterMissed" class="px-2.5 py-1 text-xs font-semibold rounded-lg bg-slate-100 text-slate-600 hover:bg-slate-200 transition cursor-pointer">
                        Missed
                    </button>
                </div>
            </div>

            <!-- Thin Progress Bar -->
            <div class="w-full h-1.5 bg-slate-100 rounded-full overflow-hidden mt-2.5">
                <div id="progressBar" class="h-full bg-indigo-600 transition-all duration-300 ease-out" style="width: 0%"></div>
            </div>
        </div>
    </header>

    <!-- Main Test Container -->
    <main class="flex-1 max-w-4xl w-full mx-auto px-4 sm:px-6 py-6 sm:py-8">

        <!-- Directions Banner -->
        <div class="bg-white border border-slate-200/90 rounded-2xl p-4 sm:p-5 mb-6 shadow-sm flex flex-col sm:flex-row sm:items-center justify-between gap-4">
            <div>
                <h2 class="text-sm font-bold text-slate-900 uppercase tracking-wider">Directions</h2>
                <p id="directionsText" class="text-sm text-slate-600 mt-1">
                    For each question, select the word or phrase closest in meaning to the bold vocabulary word. Question order and choices are shuffled every reset, and any missed words are automatically saved to your <span class="font-semibold text-rose-600">Missed Bank</span>.
                </p>
            </div>
            <div class="shrink-0 flex items-center gap-2 text-xs text-slate-500 bg-slate-50 px-3 py-2 rounded-xl border border-slate-200/70">
                <kbd class="px-1.5 py-0.5 bg-white border border-slate-300 rounded text-[11px] font-mono font-semibold text-slate-700">A–E</kbd>
                <span>or</span>
                <kbd class="px-1.5 py-0.5 bg-white border border-slate-300 rounded text-[11px] font-mono font-semibold text-slate-700">1–5</kbd>
                <span>to answer</span>
            </div>
        </div>

        <!-- Inline Words You Got Wrong Study Panel -->
        <section id="inlineMissedPanel" class="hidden bg-rose-50/80 border border-rose-200 rounded-2xl p-4 sm:p-5 mb-6 shadow-sm">
            <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 pb-3 border-b border-rose-200/80">
                <div class="flex items-center gap-2">
                    <span class="w-2.5 h-2.5 rounded-full bg-rose-600"></span>
                    <h2 class="text-sm font-bold text-rose-950">
                        Words You Got Wrong (<span id="inlineMissedTitleCount">0</span>)
                    </h2>
                </div>
                <div class="flex flex-wrap items-center gap-2">
                    <button type="button" onclick="startMissedOnlyQuiz()" class="px-3 py-1.5 text-xs font-semibold rounded-xl bg-rose-600 hover:bg-rose-700 text-white transition cursor-pointer">
                        Quiz Missed Words
                    </button>
                    <button type="button" onclick="setMode('missed')" class="px-3 py-1.5 text-xs font-semibold rounded-xl bg-white hover:bg-rose-100 text-rose-800 border border-rose-200 transition cursor-pointer">
                        Open Missed Tab
                    </button>
                </div>
            </div>
            <div id="inlineMissedChips" class="mt-3 flex flex-wrap gap-2"></div>
        </section>

        <!-- Dedicated Missed Words Tab View (Shown when "Missed" column is active) -->
        <section id="missedTabSection" class="hidden bg-white border border-rose-200 rounded-2xl p-5 sm:p-6 mb-6 shadow-sm">
            <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 pb-4 border-b border-slate-200">
                <div>
                    <span class="inline-flex items-center px-2.5 py-0.5 rounded-full text-xs font-semibold bg-rose-100 text-rose-700">
                        Missed Words Bank
                    </span>
                    <h2 class="text-xl font-bold text-slate-900 mt-1">
                        Words You Got Wrong (<span id="missedTabTotal">0</span>)
                    </h2>
                    <p class="text-xs text-slate-500 mt-0.5">
                        Review definitions and synonyms below, mark words as learned, or launch a practice quiz on your missed words.
                    </p>
                </div>
                <div class="flex flex-wrap items-center gap-2">
                    <button type="button" onclick="clearMissedBank()" class="px-3.5 py-2 text-xs font-semibold text-slate-600 hover:text-rose-700 bg-slate-100 hover:bg-rose-50 rounded-xl transition cursor-pointer">
                        Clear All
                    </button>
                    <button type="button" onclick="startMissedOnlyQuiz()" class="px-4 py-2 text-xs font-semibold text-white bg-rose-600 hover:bg-rose-700 rounded-xl shadow-sm transition cursor-pointer">
                        Quiz All Missed Words
                    </button>
                </div>
            </div>
            <div id="missedTabList" class="mt-4 space-y-3"></div>
        </section>

        <!-- Exam Mode Submit Banner (Visible only in Exam Mode) -->
        <div id="examSubmitBanner" class="hidden bg-indigo-950 text-white rounded-2xl p-4 sm:p-5 mb-6 shadow-md flex flex-col sm:flex-row items-start sm:items-center justify-between gap-4">
            <div>
                <p class="text-sm font-semibold">Exam Mode Active</p>
                <p class="text-xs text-indigo-200 mt-0.5">Answers are hidden until you submit the test for grading.</p>
            </div>
            <button type="button" id="btnSubmitExam" onclick="submitExam()" class="w-full sm:w-auto px-5 py-2.5 bg-indigo-500 hover:bg-indigo-400 text-white text-sm font-semibold rounded-xl shadow transition cursor-pointer">
                Submit Test & Grade
            </button>
        </div>

        <!-- Final Results Summary Card (Shown when completed or submitted) -->
        <div id="resultsSummary" class="hidden bg-white border-2 border-indigo-500 rounded-2xl p-6 mb-8 shadow-md">
            <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4">
                <div>
                    <span class="inline-flex items-center px-2.5 py-0.5 rounded-full text-xs font-bold bg-indigo-100 text-indigo-800">
                        Round Summary
                    </span>
                    <h3 id="summaryHeadline" class="text-2xl font-bold text-slate-900 mt-2">
                        You scored 0 / 500 (0%)
                    </h3>
                    <p id="summaryMessage" class="text-sm text-slate-600 mt-1">
                        Review any missed questions below or shuffle to try again.
                    </p>
                </div>
                <div class="flex flex-wrap gap-2">
                    <button type="button" onclick="startMissedOnlyQuiz()" id="btnRetryMissedSummary" class="hidden px-4 py-2.5 bg-rose-600 hover:bg-rose-700 text-white text-xs font-semibold rounded-xl transition cursor-pointer">
                        Drill Missed Words
                    </button>
                    <button type="button" onclick="resetTest(true)" class="px-4 py-2.5 bg-indigo-600 hover:bg-indigo-700 text-white text-xs font-semibold rounded-xl transition cursor-pointer">
                        Shuffle & Start Fresh
                    </button>
                </div>
            </div>
        </div>

        <!-- Questions List -->
        <div id="questionsContainer" class="space-y-4"></div>

        <!-- Empty Filter State -->
        <div id="emptyFilterState" class="hidden text-center py-16 bg-white rounded-2xl border border-slate-200">
            <p class="text-base font-semibold text-slate-800">No questions match this filter.</p>
            <p class="text-sm text-slate-500 mt-1">Switch back to "All" to view all questions in your current set.</p>
            <button type="button" onclick="setFilter('all')" class="mt-4 px-4 py-2 bg-indigo-600 text-white text-xs font-semibold rounded-xl hover:bg-indigo-700 transition cursor-pointer">
                Show All Questions
            </button>
        </div>

        <!-- Bottom Exam Submit Action -->
        <div id="bottomSubmitWrapper" class="hidden mt-8 flex justify-center">
            <button type="button" onclick="submitExam()" class="px-8 py-3.5 bg-indigo-600 hover:bg-indigo-700 text-white text-sm font-bold rounded-2xl shadow-lg transition cursor-pointer">
                Submit Test & View Results
            </button>
        </div>
    </main>

    <!-- Custom Confirmation Modal -->
    <div id="resetModal" class="hidden fixed inset-0 z-50 flex items-center justify-center p-4 bg-slate-900/50 backdrop-blur-xs">
        <div class="bg-white rounded-2xl max-w-md w-full p-6 shadow-xl border border-slate-200">
            <h3 class="text-lg font-bold text-slate-900">Shuffle & Start Fresh?</h3>
            <p id="resetModalDescription" class="text-sm text-slate-600 mt-2">
                This will clear your current round's answers, randomly mix up the question order, and generate new synonym choices. Your saved Missed Bank stays intact unless you clear it.
            </p>
            <div class="mt-6 flex items-center justify-end gap-3">
                <button type="button" onclick="closeResetModal()" class="px-4 py-2 text-xs font-semibold text-slate-700 bg-slate-100 hover:bg-slate-200 rounded-xl transition cursor-pointer">
                    Cancel
                </button>
                <button type="button" onclick="confirmReset()" class="px-4 py-2 text-xs font-semibold text-white bg-indigo-600 hover:bg-indigo-700 rounded-xl transition cursor-pointer">
                    Yes, Shuffle & Reset
                </button>
            </div>
        </div>
    </div>

    <!-- Missed Words Bank Study Modal -->
    <div id="missedModal" class="hidden fixed inset-0 z-50 flex items-center justify-center p-4 bg-slate-900/60 backdrop-blur-xs">
        <div class="bg-white rounded-2xl max-w-2xl w-full max-h-[85vh] flex flex-col shadow-2xl border border-slate-200">
            <div class="p-5 border-b border-slate-200 flex items-center justify-between gap-3">
                <div>
                    <span class="inline-flex items-center px-2.5 py-0.5 rounded-full text-xs font-semibold bg-rose-100 text-rose-700">
                        Personal Study List
                    </span>
                    <h3 class="text-lg font-bold text-slate-900 mt-1">
                        Words You Got Wrong (<span id="modalMissedTotal">0</span>)
                    </h3>
                </div>
                <button type="button" onclick="closeMissedModal()" class="p-2 text-slate-400 hover:text-slate-700 rounded-xl hover:bg-slate-100 transition cursor-pointer" aria-label="Close modal">
                    ✕
                </button>
            </div>

            <div id="missedModalList" class="p-5 overflow-y-auto flex-1 space-y-3"></div>

            <div class="p-4 border-t border-slate-200 bg-slate-50 rounded-b-2xl flex flex-wrap items-center justify-between gap-2">
                <button type="button" onclick="clearMissedBank()" id="btnClearMissedBank" class="px-3.5 py-2 text-xs font-semibold text-slate-600 hover:text-rose-700 hover:bg-rose-50 rounded-xl transition cursor-pointer">
                    Clear All Missed Words
                </button>
                <div class="flex items-center gap-2">
                    <button type="button" onclick="closeMissedModal()" class="px-4 py-2 text-xs font-semibold text-slate-700 bg-white border border-slate-200 hover:bg-slate-100 rounded-xl transition cursor-pointer">
                        Close
                    </button>
                    <button type="button" onclick="closeMissedModal(); startMissedOnlyQuiz();" id="btnModalQuizMissed" class="px-4 py-2 text-xs font-semibold text-white bg-rose-600 hover:bg-rose-700 rounded-xl transition cursor-pointer">
                        Practice Missed Words
                    </button>
                </div>
            </div>
        </div>
    </div>

    <!-- Toast Notification Banner -->
    <div id="toastBanner" class="hidden fixed bottom-5 left-1/2 -translate-x-1/2 z-50 bg-slate-900 text-white text-xs font-semibold px-4 py-2.5 rounded-full shadow-lg border border-slate-700">
        Shuffled question order & generated fresh answer choices
    </div>

    <script>
        // Complete 500-Word SSAT Upper Level Verbal Builder (Lessons 1–10)
        // Format: [id, word, [primarySynonym, alt1, alt2, alt3]]
        const RAW_VOCAB = [
            // LESSON 1 (1–50)
            [1, "Abate", ["Lessen", "Subside", "Diminish in intensity", "Grow weaker"]],
            [2, "Abdicate", ["Surrender", "Renounce power", "Step down from office", "Relinquish authority"]],
            [3, "Aberration", ["Departure from the norm", "Anomaly", "Unusual deviation", "Irregularity"]],
            [4, "Abhor", ["Detest", "Loathe", "Regard with disgust", "Deeply despise"]],
            [5, "Abridge", ["Shorten", "Condense", "Trim down", "Make briefer"]],
            [6, "Abstemious", ["Restrained", "Sparing in diet", "Self-disciplined", "Temperate"]],
            [7, "Abstruse", ["Difficult to understand", "Obscure", "Esoteric", "Hard to comprehend"]],
            [8, "Accentuate", ["Emphasize", "Highlight", "Underscore", "Draw attention to"]],
            [9, "Acclaim", ["Enthusiastic praise", "Public applause", "High commendation", "Warm approval"]],
            [10, "Acquiesce", ["Agree reluctantly", "Comply passively", "Give in without protest", "Consent quietly"]],
            [11, "Acumen", ["Keen judgment", "Shrewd insight", "Mental sharpness", "Astuteness"]],
            [12, "Adamant", ["Unwilling to change", "Unyielding", "Inflexible", "Resolute"]],
            [13, "Adept", ["Highly skilled", "Proficient", "Expert", "Accomplished"]],
            [14, "Adulation", ["Excessive admiration", "Servile flattery", "Lavish praise", "Idolization"]],
            [15, "Adversary", ["Opponent", "Rival", "Antagonist", "Foe"]],
            [16, "Affable", ["Friendly and approachable", "Genial", "Warm and courteous", "Good-natured"]],
            [17, "Affinity", ["Natural liking or connection", "Spontaneous rapport", "Close kinship", "Natural attraction"]],
            [18, "Alacrity", ["Cheerful eagerness", "Brisk readiness", "Lively willingness", "Prompt enthusiasm"]],
            [19, "Alleviate", ["Make less severe", "Relieve", "Ease", "Mitigate"]],
            [20, "Aloof", ["Distant and reserved", "Detached", "Cool and standoffish", "Emotionally remote"]],
            [21, "Altruistic", ["Unselfishly concerned for others", "Selfless", "Philanthropic", "Generous to others"]],
            [22, "Ambiguous", ["Having several possible meanings", "Unclear", "Open to interpretation", "Vague"]],
            [23, "Ambivalent", ["Having mixed feelings", "Uncertain", "Torn between opposites", "Conflicted"]],
            [24, "Amenable", ["Willing to cooperate", "Responsive", "Open to suggestion", "Agreeable"]],
            [25, "Anachronism", ["Something out of its proper time", "Chronological error", "Relic from another era", "Outdated custom"]],
            [26, "Analogous", ["Similar in a way that invites comparison", "Comparable", "Parallel", "Corresponding"]],
            [27, "Animosity", ["Strong hostility", "Bitter ill will", "Deep resentment", "Active enmity"]],
            [28, "Anomaly", ["Something that deviates from the norm", "Oddity", "Irregularity", "Exception to the rule"]],
            [29, "Antipathy", ["Deep dislike", "Strong aversion", "Hostility", "Distaste"]],
            [30, "Apathy", ["Lack of interest or concern", "Indifference", "Listlessness", "Emotional detachment"]],
            [31, "Appease", ["Calm by giving in", "Pacify", "Placate", "Soothe anger"]],
            [32, "Apprehensive", ["Anxious about what may happen", "Uneasy", "Fearful", "Nervous"]],
            [33, "Arbitrary", ["Based on whim rather than reason", "Capricious", "Random", "Unreasoned"]],
            [34, "Arduous", ["Requiring great effort", "Strenuous", "Grueling", "Laborious"]],
            [35, "Articulate", ["Able to express oneself clearly", "Eloquent", "Fluent", "Well-spoken"]],
            [36, "Ascetic", ["Living with strict self-denial", "Austere", "Self-denying", "Abstinent"]],
            [37, "Assuage", ["Soothe or relieve", "Allay", "Mollify", "Ease"]],
            [38, "Astute", ["Shrewd and perceptive", "Clever", "Discerning", "Sharp-witted"]],
            [39, "Audacious", ["Boldly daring", "Fearless", "Venturesome", "Brazen"]],
            [40, "Auspicious", ["Promising success", "Favorable", "Propitious", "Fortunate"]],
            [41, "Austere", ["Severe and without luxury", "Stark", "Plain and strict", "Ascetic"]],
            [42, "Avarice", ["Extreme greed for wealth", "Cupidity", "Covetousness", "Rapacity"]],
            [43, "Aversion", ["Strong dislike", "Antipathy", "Repugnance", "Distaste"]],
            [44, "Banal", ["Lacking originality", "Trite", "Hackneyed", "Commonplace"]],
            [45, "Belittle", ["Make seem unimportant", "Disparage", "Deprecate", "Minimize"]],
            [46, "Belligerent", ["Eager to fight", "Hostile and aggressive", "Pugnacious", "Combative"]],
            [47, "Benevolent", ["Kind and generous", "Charitable", "Well-meaning", "Compassionate"]],
            [48, "Benign", ["Harmless or gentle", "Kind", "Favorable", "Mild"]],
            [49, "Bolster", ["Support or strengthen", "Reinforce", "Buttress", "Shore up"]],
            [50, "Bombastic", ["Pompous and overblown in speech", "Pompous", "Grandiloquent", "Turgid"]],

            // LESSON 2 (51–100)
            [51, "Brazen", ["Bold and shameless", "Impudent", "Audacious", "Brash"]],
            [52, "Brevity", ["Shortness of expression", "Conciseness", "Briefness", "Terseness"]],
            [53, "Bucolic", ["Pleasantly rural", "Pastoral", "Rustic", "Countryside"]],
            [54, "Buttress", ["Reinforce or support", "Bolster", "Prop up", "Strengthen"]],
            [55, "Cacophony", ["Harsh mixture of sounds", "Discord", "Clamor", "Jarring noise"]],
            [56, "Cajole", ["Coax with flattery", "Wheedle", "Sweet-talk", "Persuade gently"]],
            [57, "Callous", ["Cruelly unfeeling", "Insensitive", "Hardhearted", "Cold"]],
            [58, "Candor", ["Honest frankness", "Sincerity", "Directness", "Openness"]],
            [59, "Capitulate", ["Surrender", "Yield", "Give in", "Submit"]],
            [60, "Capricious", ["Changing on a whim", "Fickle", "Unpredictable", "Impulsive"]],
            [61, "Castigate", ["Criticize severely", "Reprimand", "Chastise", "Berate"]],
            [62, "Catalyst", ["Something that speeds up change", "Stimulus", "Spark", "Trigger"]],
            [63, "Caustic", ["Bitingly sarcastic", "Scathing", "Mordant", "Sharp-tongued"]],
            [64, "Censure", ["Express strong disapproval", "Condemn", "Rebuke", "Criticize"]],
            [65, "Chagrin", ["Distress from humiliation", "Embarrassment", "Mortification", "Vexation"]],
            [66, "Charlatan", ["A fraud who claims special skill", "Impostor", "Quack", "Phony"]],
            [67, "Chicanery", ["Trickery used to deceive", "Deception", "Subterfuge", "Deceit"]],
            [68, "Circumscribe", ["Restrict within limits", "Confine", "Bound", "Limit"]],
            [69, "Circumspect", ["Cautious and watchful", "Prudent", "Wary", "Careful"]],
            [70, "Circumvent", ["Find a way around", "Bypass", "Evade", "Sidestep"]],
            [71, "Clandestine", ["Kept secret", "Covert", "Furtive", "Secretive"]],
            [72, "Clemency", ["Mercy in punishment", "Leniency", "Compassion", "Forgiveness"]],
            [73, "Coalesce", ["Come together to form a whole", "Merge", "Unite", "Fuse"]],
            [74, "Coerce", ["Force by threats", "Compel", "Intimidate", "Pressure"]],
            [75, "Cogent", ["Clear and convincing", "Persuasive", "Compelling", "Logical"]],
            [76, "Colloquial", ["Characteristic of informal speech", "Conversational", "Idiomatic", "Informal"]],
            [77, "Commiserate", ["Express sympathy", "Console", "Empathize", "Share sorrow"]],
            [78, "Compassionate", ["Sympathetic toward suffering", "Kindhearted", "Merciful", "Caring"]],
            [79, "Complacent", ["Smugly satisfied and unaware of danger", "Self-satisfied", "Unconcerned", "Smug"]],
            [80, "Compliant", ["Willing to obey", "Obedient", "Docile", "Yielding"]],
            [81, "Concede", ["Admit as true", "Acknowledge", "Grant", "Yield"]],
            [82, "Concise", ["Brief but complete", "Succinct", "Terse", "Compact"]],
            [83, "Condone", ["Accept or overlook wrongdoing", "Excuse", "Pardon", "Tolerate"]],
            [84, "Confound", ["Confuse or bewilder", "Perplex", "Baffle", "Mystify"]],
            [85, "Conjecture", ["A guess based on incomplete evidence", "Speculation", "Hypothesis", "Surmise"]],
            [86, "Connoisseur", ["An expert judge of art or taste", "Specialist", "Aficionado", "Aesthete"]],
            [87, "Consensus", ["General agreement", "Harmony", "Accord", "Unanimity"]],
            [88, "Conspicuous", ["Easily noticed", "Prominent", "Obvious", "Striking"]],
            [89, "Contemplate", ["Think deeply about", "Ponder", "Meditate on", "Reflect upon"]],
            [90, "Contentious", ["Likely to cause argument", "Controversial", "Quarrelsome", "Disputatious"]],
            [91, "Contrite", ["Feeling regret for wrongdoing", "Remorseful", "Penitent", "Repentant"]],
            [92, "Convoluted", ["Intricately twisted and complicated", "Complex", "Labyrinthine", "Tortuous"]],
            [93, "Copious", ["Abundant", "Plentiful", "Profuse", "Ample"]],
            [94, "Corroborate", ["Confirm with evidence", "Verify", "Substantiate", "Validate"]],
            [95, "Covert", ["Hidden or secret", "Clandestine", "Stealthy", "Undercover"]],
            [96, "Credulous", ["Too ready to believe", "Gullible", "Naive", "Trusting"]],
            [97, "Cryptic", ["Mysterious in meaning", "Enigmatic", "Obscure", "Puzzling"]],
            [98, "Culminate", ["Reach a final high point", "Climax", "Peak", "Conclude"]],
            [99, "Culpable", ["Deserving blame", "Guilty", "Blameworthy", "At fault"]],
            [100, "Cursory", ["Hasty and not thorough", "Superficial", "Perfunctory", "Brief"]],

            // LESSON 3 (101–150)
            [101, "Dearth", ["Scarcity or lack", "Shortage", "Deficiency", "Famine"]],
            [102, "Debacle", ["Sudden disastrous failure", "Fiasco", "Catastrophe", "Collapse"]],
            [103, "Debilitate", ["Make weak", "Enfeeble", "Sap", "Exhaust"]],
            [104, "Decorum", ["Proper and polite behavior", "Propriety", "Etiquette", "Dignity"]],
            [105, "Deference", ["Respectful submission", "Respect", "Esteem", "Reverence"]],
            [106, "Deleterious", ["Harmful", "Detrimental", "Injurious", "Damaging"]],
            [107, "Delineate", ["Describe or portray precisely", "Outline", "Depict", "Define"]],
            [108, "Demagogue", ["Leader who appeals to prejudice", "Agitator", "Rabble-rouser", "Firebrand"]],
            [109, "Denounce", ["Publicly condemn", "Criticize", "Censure", "Decry"]],
            [110, "Deplore", ["Feel or express strong disapproval", "Lament", "Condemn", "Regret deeply"]],
            [111, "Deride", ["Mock or ridicule", "Scoff at", "Jeer", "Taunt"]],
            [112, "Derivative", ["Imitative rather than original", "Unoriginal", "Copied", "Secondhand"]],
            [113, "Desiccate", ["Dry out completely", "Dehydrate", "Parch", "Wither"]],
            [114, "Despondent", ["In low spirits from loss of hope", "Dejected", "Forlorn", "Disheartened"]],
            [115, "Despot", ["Cruel and absolute ruler", "Tyrant", "Dictator", "Autocrat"]],
            [116, "Destitute", ["Extremely poor", "Impoverished", "Penniless", "Needy"]],
            [117, "Deter", ["Discourage from acting", "Prevent", "Dissuade", "Hinder"]],
            [118, "Detrimental", ["Tending to cause harm", "Harmful", "Damaging", "Adverse"]],
            [119, "Devious", ["Showing skillful use of underhand tactics", "Crafty", "Sly", "Deceitful"]],
            [120, "Didactic", ["Intended to teach", "Instructive", "Educational", "Moralizing"]],
            [121, "Diffident", ["Modest or shy from lack of confidence", "Timid", "Bashful", "Reserved"]],
            [122, "Digress", ["Stray from the main subject", "Ramble", "Deviate", "Wander"]],
            [123, "Diligent", ["Showing steady, careful effort", "Industrious", "Hardworking", "Assiduous"]],
            [124, "Diminish", ["Make or become less", "Decrease", "Reduce", "Lessen"]],
            [125, "Discern", ["Perceive or recognize clearly", "Detect", "Distinguish", "Make out"]],
            [126, "Discrepancy", ["Lack of compatibility or similarity", "Inconsistency", "Difference", "Mismatch"]],
            [127, "Disdain", ["Feeling that someone is unworthy", "Contempt", "Scorn", "Arrogance"]],
            [128, "Disingenuous", ["Not candid or sincere", "Insincere", "Deceitful", "Calculating"]],
            [129, "Disparage", ["Regard or represent as of little worth", "Belittle", "Denigrate", "Criticize"]],
            [130, "Disparate", ["Essentially different in kind", "Distinct", "Contrasting", "Dissimilar"]],
            [131, "Disseminate", ["Spread widely", "Distribute", "Circulate", "Broadcast"]],
            [132, "Dissent", ["Hold or express differing opinions", "Disagree", "Protest", "Object"]],
            [133, "Dissipate", ["Disperse or scatter", "Vanish", "Squander", "Dissolve"]],
            [134, "Divergent", ["Tending to be different or develop differently", "Differing", "Separate", "Varying"]],
            [135, "Docile", ["Ready to accept control or instruction", "Obedient", "Compliant", "Submissive"]],
            [136, "Dogmatic", ["Inclined to lay down principles as undeniably true", "Opinionated", "Rigid", "Authoritarian"]],
            [137, "Dormant", ["Temporarily inactive", "Sleeping", "Latent", "Quiescent"]],
            [138, "Dubious", ["Hesitating or doubting", "Uncertain", "Questionable", "Skeptical"]],
            [139, "Duplicity", ["Deceitfulness", "Double-dealing", "Fraud", "Treachery"]],
            [140, "Eccentric", ["Unconventional and slightly strange", "Quirky", "Unusual", "Offbeat"]],
            [141, "Eclectic", ["Deriving ideas from a broad range of sources", "Diverse", "Varied", "Wide-ranging"]],
            [142, "Efficacy", ["Ability to produce a desired result", "Effectiveness", "Potency", "Success"]],
            [143, "Effrontery", ["Insolent or impertinent behavior", "Audacity", "Nerve", "Impudence"]],
            [144, "Egregious", ["Outstandingly bad", "Flagrant", "Glaring", "Shocking"]],
            [145, "Elated", ["Ecstatically happy", "Overjoyed", "Jubilant", "Thrilled"]],
            [146, "Elegy", ["Poem of serious reflection or lament", "Dirge", "Lament", "Requiem"]],
            [147, "Elicit", ["Draw out a response or reaction", "Evoke", "Extract", "Provoke"]],
            [148, "Eloquent", ["Fluent or persuasive in speaking", "Articulate", "Expressive", "Silver-tongued"]],
            [149, "Elucidate", ["Make clear", "Explain", "Clarify", "Illuminate"]],
            [150, "Elusive", ["Difficult to find, catch, or achieve", "Evasive", "Slippery", "Fleeting"]],

            // LESSON 4 (151–200)
            [151, "Embellish", ["Make more attractive by adding details", "Decorate", "Adorn", "Exaggerate"]],
            [152, "Emulate", ["Match or surpass by imitation", "Imitate", "Follow", "Mirror"]],
            [153, "Enervate", ["Cause to feel drained of energy", "Weaken", "Exhaust", "Debilitate"]],
            [154, "Engender", ["Cause or give rise to", "Produce", "Generate", "Provoke"]],
            [155, "Enigma", ["Person or thing that is mysterious", "Mystery", "Puzzle", "Riddle"]],
            [156, "Enmity", ["State of being actively opposed or hostile", "Hostility", "Animosity", "Hatred"]],
            [157, "Ephemeral", ["Lasting for a very short time", "Fleeting", "Transient", "Short-lived"]],
            [158, "Equanimity", ["Mental calmness and composure", "Composure", "Serenity", "Poise"]],
            [159, "Equivocal", ["Open to more than one interpretation", "Ambiguous", "Unclear", "Vague"]],
            [160, "Eradicate", ["Destroy completely", "Eliminate", "Wipe out", "Uproot"]],
            [161, "Erratic", ["Not even or regular in pattern", "Unpredictable", "Inconsistent", "Irregular"]],
            [162, "Erudite", ["Having or showing great knowledge", "Scholarly", "Learned", "Well-read"]],
            [163, "Esoteric", ["Intended for a small group with specialized knowledge", "Obscure", "Arcane", "Abstruse"]],
            [164, "Espouse", ["Adopt or support a cause or belief", "Champion", "Advocate", "Embrace"]],
            [165, "Ethereal", ["Extremely delicate and light", "Heavenly", "Airy", "Delicate"]],
            [166, "Euphemism", ["Mild expression substituted for a harsh one", "Understatement", "Polite term", "Softened phrase"]],
            [167, "Exacerbate", ["Make a bad situation worse", "Worsen", "Aggravate", "Intensify"]],
            [168, "Exalt", ["Hold in very high regard", "Praise", "Glorify", "Elevate"]],
            [169, "Exasperate", ["Irritate intensely", "Infuriate", "Annoy", "Frustrate"]],
            [170, "Exemplary", ["Serving as a desirable model", "Ideal", "Model", "Commendable"]],
            [171, "Exhaustive", ["Including all elements or aspects", "Thorough", "Comprehensive", "Complete"]],
            [172, "Exonerate", ["Absolve from blame or fault", "Acquit", "Clear", "Vindicate"]],
            [173, "Expedite", ["Make an action happen sooner", "Accelerate", "Speed up", "Hasten"]],
            [174, "Explicit", ["Stated clearly and in detail", "Clear", "Direct", "Unambiguous"]],
            [175, "Extol", ["Praise enthusiastically", "Laud", "Acclaim", "Glorify"]],
            [176, "Extraneous", ["Irrelevant or unrelated", "Unrelated", "Superfluous", "Inessential"]],
            [177, "Extricate", ["Free from a constraint or difficulty", "Release", "Disentangle", "Rescue"]],
            [178, "Exuberant", ["Filled with lively energy and excitement", "Enthusiastic", "Effervescent", "High-spirited"]],
            [179, "Facade", ["Outward appearance that is maintained to conceal", "Front", "Veneer", "Disguise"]],
            [180, "Facetious", ["Treating serious issues with inappropriate humor", "Flippant", "Joking", "Tongue-in-cheek"]],
            [181, "Fallacious", ["Based on a mistaken belief", "False", "Misleading", "Erroneous"]],
            [182, "Fastidious", ["Very attentive to accuracy and detail", "Meticulous", "Picky", "Particular"]],
            [183, "Fathom", ["Understand after much thought", "Comprehend", "Grasp", "Measure"]],
            [184, "Fatuous", ["Silly and pointless", "Foolish", "Inane", "Mindless"]],
            [185, "Fecund", ["Producing an abundance of offspring or new growth", "Fertile", "Productive", "Prolific"]],
            [186, "Fervent", ["Having or displaying a passionate intensity", "Passionate", "Ardent", "Zealous"]],
            [187, "Fickle", ["Changing frequently in loyalties or affections", "Capricious", "Inconstant", "Changeable"]],
            [188, "Flagrant", ["Conspicuously or obviously offensive", "Blatant", "Glaring", "Egregious"]],
            [189, "Flippant", ["Not showing a serious or respectful attitude", "Frivolous", "Facetious", "Disrespectful"]],
            [190, "Florid", ["Excessively intricate or elaborate", "Ornate", "Flowery", "Flushed"]],
            [191, "Flout", ["Openly disregard a rule or convention", "Defy", "Disregard", "Scorn"]],
            [192, "Forbearance", ["Patient self-control", "Patience", "Tolerance", "Restraint"]],
            [193, "Formidable", ["Inspiring fear or respect through being impressively large", "Intimidating", "Daunting", "Powerful"]],
            [194, "Fortuitous", ["Happening by a lucky chance", "Accidental", "Lucky", "Serendipitous"]],
            [195, "Frugal", ["Sparing or economical with regard to money", "Thrifty", "Economical", "Prudent"]],
            [196, "Furtive", ["Attempting to avoid notice or attention", "Secretive", "Stealthy", "Sly"]],
            [197, "Futile", ["Incapable of producing any useful result", "Pointless", "Vain", "Useless"]],
            [198, "Garrulous", ["Excessively talkative", "Loquacious", "Chatty", "Wordy"]],
            [199, "Genial", ["Friendly and cheerful", "Affable", "Cordial", "Warm"]],
            [200, "Gregarious", ["Fond of company", "Sociable", "Outgoing", "Convivial"]],

            // LESSON 5 (201–250)
            [201, "Guile", ["Sly or cunning intelligence", "Cunning", "Deceit", "Craftiness"]],
            [202, "Gullible", ["Easily persuaded to believe something", "Credulous", "Naive", "Trusting"]],
            [203, "Hackneyed", ["Lacking significance through having been overused", "Trite", "Banal", "Clichéd"]],
            [204, "Hapless", ["Unfortunate", "Unlucky", "Ill-fated", "Wretched"]],
            [205, "Harangue", ["Lengthy and aggressive speech", "Tirade", "Rant", "Diatribe"]],
            [206, "Haughty", ["Arrogantly superior and disdainful", "Arrogant", "Proud", "Conceited"]],
            [207, "Hedonist", ["Person who believes pleasure is the highest good", "Pleasure-seeker", "Sensualist", "Sybarite"]],
            [208, "Heresy", ["Opinion profoundly at odds with accepted beliefs", "Unorthodoxy", "Dissent", "Blasphemy"]],
            [209, "Hiatus", ["Pause or gap in a sequence or activity", "Break", "Interval", "Interruption"]],
            [210, "Hierarchy", ["System in which people are ranked by status", "Ranking", "Pecking order", "Chain of command"]],
            [211, "Homogeneous", ["Of the same kind", "Uniform", "Identical", "Consistent"]],
            [212, "Hubris", ["Excessive pride or self-confidence", "Arrogance", "Conceit", "Vanity"]],
            [213, "Hypocritical", ["Behaving in a way that contradicts stated beliefs", "Insincere", "Two-faced", "Deceitful"]],
            [214, "Iconoclast", ["Person who attacks cherished beliefs or institutions", "Rebel", "Nonconformist", "Critic"]],
            [215, "Idiosyncrasy", ["Mode of behavior peculiar to an individual", "Quirk", "Eccentricity", "Peculiarity"]],
            [216, "Ignominious", ["Deserving or causing public disgrace", "Shameful", "Humiliating", "Dishonorable"]],
            [217, "Immutable", ["Unchanging over time", "Unchangeable", "Permanent", "Fixed"]],
            [218, "Impartial", ["Treating all rivals or disputants equally", "Unbiased", "Neutral", "Objective"]],
            [219, "Impeccable", ["In accordance with the highest standards", "Flawless", "Faultless", "Spotless"]],
            [220, "Impede", ["Delay or prevent by obstructing", "Hinder", "Obstruct", "Block"]],
            [221, "Imperious", ["Assuming power or authority without justification", "Domineering", "Overbearing", "Commanding"]],
            [222, "Impetuous", ["Acting or done quickly without thought", "Impulsive", "Rash", "Hasty"]],
            [223, "Implacable", ["Unable to be appeased or placated", "Relentless", "Unforgiving", "Inexorable"]],
            [224, "Implicit", ["Implied though not plainly expressed", "Unspoken", "Understood", "Tacit"]],
            [225, "Impudent", ["Not showing due respect for another person", "Insolent", "Cheeky", "Brazen"]],
            [226, "Inadvertent", ["Not resulting from deliberate planning", "Unintentional", "Accidental", "Unintended"]],
            [227, "Inane", ["Silly or stupid", "Foolish", "Senseless", "Fatuous"]],
            [228, "Incisive", ["Intelligently analytical and clear-thinking", "Penetrating", "Sharp", "Keen"]],
            [229, "Incongruous", ["Not in harmony or keeping with surroundings", "Out of place", "Inappropriate", "Mismatched"]],
            [230, "Incorrigible", ["Not able to be corrected or reformed", "Incurable", "Hopeless", "Habitual"]],
            [231, "Indifferent", ["Having no particular interest or sympathy", "Unconcerned", "Apathetic", "Detached"]],
            [232, "Indigent", ["Poor or needy", "Impoverished", "Destitute", "Penniless"]],
            [233, "Indignant", ["Feeling or showing anger at unfair treatment", "Resentful", "Offended", "Outraged"]],
            [234, "Indolent", ["Wanting to avoid activity or exertion", "Lazy", "Slothful", "Idle"]],
            [235, "Ineffable", ["Too great or extreme to be expressed in words", "Indescribable", "Inexpressible", "Beyond words"]],
            [236, "Inept", ["Having or showing no skill", "Clumsy", "Incompetent", "Bungling"]],
            [237, "Inexorable", ["Impossible to stop or prevent", "Relentless", "Unstoppable", "Unyielding"]],
            [238, "Ingenious", ["Clever, original, and inventive", "Inventive", "Resourceful", "Brilliant"]],
            [239, "Ingenuous", ["Innocent and unsuspecting", "Naive", "Candid", "Artless"]],
            [240, "Inherent", ["Existing in something as a permanent attribute", "Innate", "Intrinsic", "Built-in"]],
            [241, "Innocuous", ["Not harmful or offensive", "Harmless", "Benign", "Mild"]],
            [242, "Inscrutable", ["Impossible to understand or interpret", "Mysterious", "Enigmatic", "Unfathomable"]],
            [243, "Insidious", ["Proceeding in a gradual, subtle way with harmful effects", "Treacherous", "Stealthy", "Deceptive"]],
            [244, "Insipid", ["Lacking flavor, vigor, or interest", "Bland", "Dull", "Uninspiring"]],
            [245, "Insolent", ["Showing a rude and arrogant lack of respect", "Impudent", "Disrespectful", "Impertinent"]],
            [246, "Instigate", ["Bring about or initiate an action or event", "Provoke", "Incite", "Trigger"]],
            [247, "Insular", ["Ignorant of or uninterested in cultures outside one's own", "Narrow-minded", "Isolated", "Provincial"]],
            [248, "Intangible", ["Unable to be touched or grasped", "Abstract", "Immaterial", "Elusive"]],
            [249, "Integral", ["Necessary to make a whole complete", "Essential", "Fundamental", "Vital"]],
            [250, "Intrepid", ["Fearless and adventurous", "Bold", "Courageous", "Daring"]],

            // LESSON 6 (251–300)
            [251, "Intrinsic", ["Belonging naturally; essential", "Inherent", "Innate", "Fundamental"]],
            [252, "Inundate", ["Overwhelm with things or people to be dealt with", "Flood", "Swamp", "Deluge"]],
            [253, "Irascible", ["Having or showing a tendency to be easily angered", "Irritable", "Hot-tempered", "Cranky"]],
            [254, "Ironic", ["Happening in the opposite way to what is expected", "Sarcastic", "Paradoxical", "Wry"]],
            [255, "Irreverent", ["Showing a lack of respect for people or things generally taken seriously", "Disrespectful", "Flippant", "Impudent"]],
            [256, "Jaded", ["Tired, bored, or lacking enthusiasm after having had too much", "Weary", "Cynical", "World-weary"]],
            [257, "Jovial", ["Cheerful and friendly", "Jolly", "Merry", "Genial"]],
            [258, "Judicious", ["Having, showing, or done with good judgment", "Wise", "Prudent", "Sensible"]],
            [259, "Juxtapose", ["Place or deal with close together for contrasting effect", "Place side by side", "Compare", "Contrast"]],
            [260, "Labyrinth", ["Complicated irregular network of passages", "Maze", "Tangle", "Web"]],
            [261, "Laconic", ["Using very few words", "Brief", "Terse", "Concise"]],
            [262, "Lament", ["Passionate expression of grief or sorrow", "Mourn", "Grieve", "Deplore"]],
            [263, "Languid", ["Displaying or having a disinclination for physical exertion", "Sluggish", "Listless", "Lethargic"]],
            [264, "Latent", ["Existing but not yet developed or manifest", "Hidden", "Dormant", "Potential"]],
            [265, "Laudable", ["Deserving praise and commendation", "Praiseworthy", "Admirable", "Commendable"]],
            [266, "Lavish", ["Sumptuously rich, elaborate, or luxurious", "Extravagant", "Generous", "Abundant"]],
            [267, "Lethargic", ["Affected by lethargy; sluggish and apathetic", "Sluggish", "Tired", "Torpid"]],
            [268, "Levity", ["Treatment of a serious matter with humor", "Lightheartedness", "Frivolity", "Humor"]],
            [269, "Loquacious", ["Tending to talk a great deal", "Talkative", "Garrulous", "Chatty"]],
            [270, "Lucid", ["Expressed clearly; easy to understand", "Clear", "Intelligible", "Transparent"]],
            [271, "Lugubrious", ["Looking or sounding sad and dismal", "Mournful", "Gloomy", "Melancholy"]],
            [272, "Magnanimous", ["Generous or forgiving, especially toward a rival", "Noble", "Generous", "Chivalrous"]],
            [273, "Malicious", ["Intending or intended to do harm", "Spiteful", "Malevolent", "Cruel"]],
            [274, "Malleable", ["Easily influenced; pliable", "Adaptable", "Flexible", "Impressionable"]],
            [275, "Mandate", ["Official order or commission to do something", "Command", "Directive", "Decree"]],
            [276, "Manifest", ["Clear or obvious to the eye or mind", "Obvious", "Evident", "Apparent"]],
            [277, "Maverick", ["Unorthodox or independent-minded person", "Nonconformist", "Rebel", "Individualist"]],
            [278, "Meander", ["Follow a winding course", "Wander", "Ramble", "Wind"]],
            [279, "Melancholy", ["Feeling of pensive sadness", "Sadness", "Sorrow", "Gloom"]],
            [280, "Mendacious", ["Not telling the truth", "Lying", "Dishonest", "Untruthful"]],
            [281, "Mercurial", ["Subject to sudden or unpredictable changes of mood", "Volatile", "Changeable", "Capricious"]],
            [282, "Meticulous", ["Showing great attention to detail", "Careful", "Thorough", "Fastidious"]],
            [283, "Misanthrope", ["Person who dislikes humankind", "Cynic", "Recluse", "Hater of people"]],
            [284, "Mitigate", ["Make less severe, serious, or painful", "Alleviate", "Reduce", "Lessen"]],
            [285, "Mollify", ["Appease the anger or anxiety of", "Pacify", "Soothe", "Calm"]],
            [286, "Monotonous", ["Dull, tedious, and repetitious", "Boring", "Repetitive", "Unvarying"]],
            [287, "Morose", ["Sullen and ill-tempered", "Gloomy", "Sullen", "Glum"]],
            [288, "Mundane", ["Lacking interest or excitement; dull", "Ordinary", "Everyday", "Routine"]],
            [289, "Munificent", ["Larger or more generous than is usual or necessary", "Generous", "Bountiful", "Lavish"]],
            [290, "Myopic", ["Lacking imagination, foresight, or intellectual insight", "Shortsighted", "Narrow-minded", "Nearsighted"]],
            [291, "Nefarious", ["Wicked or criminal", "Villainous", "Evil", "Sinister"]],
            [292, "Negligent", ["Failing to take proper care in doing something", "Careless", "Remiss", "Inattentive"]],
            [293, "Neophyte", ["Person who is new to a subject, skill, or belief", "Beginner", "Novice", "Newcomer"]],
            [294, "Nonchalant", ["Feeling or appearing casually calm and relaxed", "Unconcerned", "Casual", "Cool"]],
            [295, "Nostalgia", ["Sentimental longing for the past", "Wistfulness", "Reminiscence", "Longing"]],
            [296, "Notorious", ["Famous or well known for some bad quality or deed", "Infamous", "Disreputable", "Scandalous"]],
            [297, "Novel", ["New or unusual in an interesting way", "New", "Original", "Innovative"]],
            [298, "Nuance", ["Subtle difference in or shade of meaning", "Subtlety", "Distinction", "Shade"]],
            [299, "Obdurate", ["Stubbornly refusing to change one's opinion", "Stubborn", "Obstinate", "Unyielding"]],
            [300, "Obfuscate", ["Render obscure, unclear, or unintelligible", "Confuse", "Cloud", "Muddy"]],

            // LESSON 7 (301–350)
            [301, "Oblivious", ["Not aware of or not concerned about what is happening", "Unaware", "Heedless", "Unmindful"]],
            [302, "Obscure", ["Not discovered or known about; uncertain", "Unclear", "Hidden", "Vague"]],
            [303, "Obsequious", ["Obedient or attentive to an excessive or servile degree", "Servile", "Fawning", "Sycophantic"]],
            [304, "Obstinate", ["Stubbornly refusing to change one's opinion", "Stubborn", "Headstrong", "Obdurate"]],
            [305, "Obtuse", ["Annoyingly insensitive or slow to understand", "Dull", "Slow-witted", "Insensitive"]],
            [306, "Ominous", ["Giving the impression that something bad is going to happen", "Threatening", "Menacing", "Foreboding"]],
            [307, "Opaque", ["Not able to be seen through; hard to understand", "Cloudy", "Unclear", "Obscure"]],
            [308, "Opulent", ["Ostentatiously rich and luxurious", "Wealthy", "Luxurious", "Sumptuous"]],
            [309, "Ornate", ["Made in an intricate shape or decorated with complex patterns", "Elaborate", "Decorative", "Florid"]],
            [310, "Orthodox", ["Conforming to what is generally or traditionally accepted", "Traditional", "Conventional", "Standard"]],
            [311, "Ostentatious", ["Characterized by vulgar or pretentious display", "Showy", "Flashy", "Pretentious"]],
            [312, "Pacify", ["Quell the anger, agitation, or excitement of", "Calm", "Appease", "Soothe"]],
            [313, "Palpable", ["So intense as to seem almost tangible", "Tangible", "Noticeable", "Perceptible"]],
            [314, "Panacea", ["Solution or remedy for all difficulties or diseases", "Cure-all", "Universal remedy", "Elixir"]],
            [315, "Paradox", ["Seemingly absurd statement that may prove to be true", "Contradiction", "Puzzle", "Enigma"]],
            [316, "Paragon", ["Person or thing regarded as a perfect example", "Model", "Ideal", "Epitome"]],
            [317, "Parody", ["Imitation of the style of a writer with deliberate exaggeration", "Satire", "Spoof", "Caricature"]],
            [318, "Parsimonious", ["Unwilling to spend money or use resources", "Stingy", "Miserly", "Frugal"]],
            [319, "Partisan", ["Strong supporter of a party, cause, or person", "Biased", "One-sided", "Supporter"]],
            [320, "Patronize", ["Treat with an apparent kindness that betrays superiority", "Condescend to", "Talk down to", "Support"]],
            [321, "Paucity", ["Presence of something only in small or insufficient quantities", "Scarcity", "Shortage", "Dearth"]],
            [322, "Pedantic", ["Excessively concerned with minor details and rules", "Fussy", "Bookish", "Nitpicking"]],
            [323, "Penchant", ["Strong or habitual liking for something", "Fondness", "Inclination", "Preference"]],
            [324, "Penitent", ["Feeling or showing sorrow and regret for having done wrong", "Remorseful", "Contrite", "Repentant"]],
            [325, "Pensive", ["Engaged in, involving, or reflecting deep or serious thought", "Thoughtful", "Reflective", "Meditative"]],
            [326, "Perfidious", ["Deceitful and untrustworthy", "Treacherous", "Disloyal", "Faithless"]],
            [327, "Perfunctory", ["Carried out with a minimum of effort or reflection", "Cursory", "Routine", "Mechanical"]],
            [328, "Peripheral", ["Relating to or situated on the edge or periphery", "Marginal", "Secondary", "Outer"]],
            [329, "Pernicious", ["Having a harmful effect, especially in a gradual or subtle way", "Harmful", "Destructive", "Deadly"]],
            [330, "Perpetuate", ["Make continue indefinitely", "Preserve", "Maintain", "Sustain"]],
            [331, "Perspicacious", ["Having a ready insight into and understanding of things", "Astute", "Shrewd", "Perceptive"]],
            [332, "Pertinent", ["Relevant or applicable to a particular matter", "Relevant", "Apposite", "Germane"]],
            [333, "Pervasive", ["Spreading widely throughout an area or group", "Widespread", "Ubiquitous", "Prevalent"]],
            [334, "Petulant", ["Childishly sulky or bad-tempered", "Peevish", "Cranky", "Irritable"]],
            [335, "Philanthropic", ["Seeking to promote the welfare of others", "Charitable", "Benevolent", "Altruistic"]],
            [336, "Phlegmatic", ["Having an unemotional and stolidly calm disposition", "Calm", "Unemotional", "Stoic"]],
            [337, "Pious", ["Devoutly religious", "Devout", "Reverent", "Godly"]],
            [338, "Pithy", ["Concise and forcefully expressive", "Concise", "Succinct", "Terse"]],
            [339, "Placate", ["Make someone less angry or hostile", "Appease", "Pacify", "Mollify"]],
            [340, "Placid", ["Not easily upset or excited", "Calm", "Tranquil", "Serene"]],
            [341, "Plausible", ["Seeming reasonable or probable", "Believable", "Credible", "Likely"]],
            [342, "Plethora", ["Large or excessive amount of something", "Abundance", "Excess", "Surplus"]],
            [343, "Poignant", ["Evoking a keen sense of sadness or regret", "Touching", "Moving", "Heartfelt"]],
            [344, "Polarize", ["Divide or cause to divide into two sharply contrasting groups", "Divide", "Split", "Separate"]],
            [345, "Pragmatic", ["Dealing with things sensibly and realistically", "Practical", "Realistic", "Matter-of-fact"]],
            [346, "Precarious", ["Not securely held or in position; dangerously likely to fall", "Unstable", "Risky", "Hazardous"]],
            [347, "Precedent", ["Earlier event or action regarded as an example or guide", "Model", "Example", "Standard"]],
            [348, "Precocious", ["Having developed certain abilities at an earlier age than usual", "Advanced", "Gifted", "Bright"]],
            [349, "Predilection", ["Preference or special liking for something", "Preference", "Penchant", "Partiality"]],
            [350, "Preeminent", ["Surpassing all others; very distinguished", "Foremost", "Leading", "Supreme"]],

            // LESSON 8 (351–400)
            [351, "Pretentious", ["Attempting to impress by affecting greater importance", "Pompous", "Ostentatious", "Affected"]],
            [352, "Prevalent", ["Widespread in a particular area at a particular time", "Widespread", "Common", "Pervasive"]],
            [353, "Prodigal", ["Spending money or resources freely and recklessly", "Extravagant", "Wasteful", "Lavish"]],
            [354, "Prodigious", ["Remarkably or impressively great in extent, size, or degree", "Enormous", "Immense", "Extraordinary"]],
            [355, "Profane", ["Relating or devoted to that which is not sacred; irreverent", "Irreverent", "Secular", "Blasphemous"]],
            [356, "Profligate", ["Recklessly extravagant or wasteful in the use of resources", "Wasteful", "Extravagant", "Dissolute"]],
            [357, "Profound", ["Very great or intense; having deep insight", "Deep", "Insightful", "Intense"]],
            [358, "Profuse", ["Exuberantly plentiful; abundant", "Abundant", "Copious", "Lavish"]],
            [359, "Proliferate", ["Increase rapidly in numbers; multiply", "Multiply", "Expand", "Mushroom"]],
            [360, "Prolific", ["Producing much fruit or foliage or many works", "Productive", "Creative", "Fertile"]],
            [361, "Propensity", ["Inclination or natural tendency to behave in a particular way", "Tendency", "Inclination", "Proclivity"]],
            [362, "Propitious", ["Giving or indicating a good chance of success", "Favorable", "Auspicious", "Promising"]],
            [363, "Prosaic", ["Having the style or diction of prose; lacking poetic beauty", "Ordinary", "Dull", "Mundane"]],
            [364, "Provincial", ["Of or concerning the regions outside the capital; unsophisticated", "Narrow-minded", "Insular", "Rural"]],
            [365, "Prudent", ["Acting with or showing care and thought for the future", "Wise", "Cautious", "Sensible"]],
            [366, "Pugnacious", ["Eager or quick to argue, quarrel, or fight", "Combative", "Belligerent", "Aggressive"]],
            [367, "Punctilious", ["Showing great attention to detail or correct behavior", "Meticulous", "Conscientious", "Scrupulous"]],
            [368, "Quaint", ["Attractively unusual or old-fashioned", "Charming", "Picturesque", "Old-fashioned"]],
            [369, "Quandary", ["State of perplexity or uncertainty over what to do", "Dilemma", "Predicament", "Plight"]],
            [370, "Querulous", ["Complaining in a petulant or whining manner", "Whining", "Complaining", "Peevish"]],
            [371, "Quixotic", ["Exceedingly idealistic; unrealistic and impractical", "Idealistic", "Impractical", "Romantic"]],
            [372, "Rancor", ["Bitterness or resentfulness, especially when long-standing", "Bitterness", "Resentment", "Animosity"]],
            [373, "Rebuke", ["Express sharp disapproval or criticism of", "Reprimand", "Scold", "Censure"]],
            [374, "Recalcitrant", ["Having an obstinately uncooperative attitude toward authority", "Defiant", "Uncooperative", "Stubborn"]],
            [375, "Recant", ["Say that one no longer holds an opinion or belief", "Retract", "Renounce", "Take back"]],
            [376, "Reclusive", ["Avoiding the company of other people; solitary", "Solitary", "Isolated", "Withdrawn"]],
            [377, "Reconcile", ["Restore friendly relations between", "Reunite", "Settle", "Harmonize"]],
            [378, "Redundant", ["Not or no longer needed or useful; superfluous", "Superfluous", "Unnecessary", "Repetitive"]],
            [379, "Refute", ["Prove a statement or theory to be wrong or false", "Disprove", "Rebut", "Debunk"]],
            [380, "Relegate", ["Consign or dismiss to an inferior rank or position", "Downgrade", "Demote", "Assign"]],
            [381, "Relinquish", ["Voluntarily cease to keep or claim; give up", "Surrender", "Abandon", "Give up"]],
            [382, "Remorse", ["Deep regret or guilt for a wrong committed", "Regret", "Contrition", "Guilt"]],
            [383, "Renounce", ["Formally declare one's abandonment of a claim or belief", "Abandon", "Reject", "Give up"]],
            [384, "Replete", ["Filled or well-supplied with something", "Full", "Abundant", "Packed"]],
            [385, "Reprehensible", ["Deserving censure or condemnation", "Blameworthy", "Deplorable", "Shameful"]],
            [386, "Reprimand", ["Rebuke someone, especially officially", "Scold", "Rebuke", "Admonish"]],
            [387, "Reproach", ["Address someone in such a way as to express disapproval", "Criticize", "Scold", "Blame"]],
            [388, "Repudiate", ["Refuse to accept or be associated with", "Reject", "Disown", "Renounce"]],
            [389, "Resilient", ["Able to withstand or recover quickly from difficult conditions", "Tough", "Flexible", "Buoyant"]],
            [390, "Resolute", ["Admirably purposeful, determined, and unwavering", "Determined", "Steadfast", "Firm"]],
            [391, "Reticent", ["Not revealing one's thoughts or feelings readily", "Reserved", "Quiet", "Taciturn"]],
            [392, "Revere", ["Feel deep respect or admiration for", "Venerate", "Admire", "Honor"]],
            [393, "Rhetoric", ["Art of effective or persuasive speaking or writing", "Oratory", "Eloquence", "Expression"]],
            [394, "Rigorous", ["Extremely thorough, exhaustive, or accurate", "Strict", "Thorough", "Exact"]],
            [395, "Robust", ["Strong and healthy; vigorous", "Sturdy", "Vigorous", "Strong"]],
            [396, "Rudimentary", ["Involving or limited to basic principles", "Basic", "Elementary", "Primitive"]],
            [397, "Ruminate", ["Think deeply about something", "Ponder", "Contemplate", "Meditate"]],
            [398, "Sagacious", ["Having or showing keen mental discernment and good judgment", "Wise", "Astute", "Shrewd"]],
            [399, "Salient", ["Most noticeable or important", "Prominent", "Notable", "Striking"]],
            [400, "Sanction", ["Official permission or approval for an action", "Approve", "Authorize", "Penalty"]],

            // LESSON 9 (401–450)
            [401, "Sanguine", ["Optimistic or positive, especially in a bad situation", "Optimistic", "Hopeful", "Confident"]],
            [402, "Sardonic", ["Grimly mocking or cynical", "Mocking", "Cynical", "Scornful"]],
            [403, "Satiate", ["Satisfy a desire or an appetite to the full", "Satisfy", "Fill", "Quench"]],
            [404, "Scrupulous", ["Diligent, thorough, and extremely attentive to details", "Conscientious", "Meticulous", "Honest"]],
            [405, "Scrutinize", ["Examine or inspect closely and thoroughly", "Inspect", "Examine", "Analyze"]],
            [406, "Secluded", ["Not seen or visited by many people; sheltered and private", "Isolated", "Private", "Remote"]],
            [407, "Sedentary", ["Tending to spend much time seated; somewhat inactive", "Inactive", "Stationary", "Seated"]],
            [408, "Serene", ["Calm, peaceful, and untroubled", "Peaceful", "Calm", "Tranquil"]],
            [409, "Servile", ["Having or showing an excessive willingness to serve or please", "Submissive", "Obsequious", "Slavish"]],
            [410, "Skeptical", ["Not easily convinced; having doubts or reservations", "Doubtful", "Cynical", "Dubious"]],
            [411, "Slothful", ["Lazy", "Indolent", "Idle", "Sluggish"]],
            [412, "Solicitous", ["Characterized by or showing interest or concern", "Concerned", "Attentive", "Caring"]],
            [413, "Solitary", ["Done or existing alone", "Alone", "Lonely", "Reclusive"]],
            [414, "Somber", ["Dark or dull in color or tone; gloomy", "Gloomy", "Serious", "Grave"]],
            [415, "Soporific", ["Tending to induce drowsiness or sleep", "Sleep-inducing", "Sedative", "Drowsy"]],
            [416, "Sordid", ["Involving ignoble actions and motives; dirty or squalid", "Vile", "Filthy", "Corrupt"]],
            [417, "Specious", ["Superficially plausible, but actually wrong", "Misleading", "Deceptive", "Fallacious"]],
            [418, "Sporadic", ["Occurring at irregular intervals or only in a few places", "Occasional", "Intermittent", "Infrequent"]],
            [419, "Spurious", ["Not being what it purports to be; false or fake", "Fake", "False", "Counterfeit"]],
            [420, "Squander", ["Waste something in a reckless and foolish manner", "Waste", "Frivolously spend", "Dissipate"]],
            [421, "Stagnant", ["Showing no activity; dull and sluggish", "Inactive", "Motionless", "Sluggish"]],
            [422, "Static", ["Lacking in movement, action, or change", "Unchanging", "Stationary", "Fixed"]],
            [423, "Steadfast", ["Resolutely or dutifully firm and unwavering", "Loyal", "Resolute", "Unwavering"]],
            [424, "Stoic", ["Person who can endure pain or hardship without showing feelings", "Unemotional", "Impassive", "Patient"]],
            [425, "Stringent", ["Strict, precise, and exacting", "Strict", "Rigorous", "Severe"]],
            [426, "Stupefy", ["Make unable to think or feel properly", "Astonish", "Stun", "Daze"]],
            [427, "Subjugate", ["Bring under domination or control, especially by conquest", "Conquer", "Subdue", "Oppress"]],
            [428, "Sublime", ["Of such excellence, grandeur, or beauty as to inspire great admiration", "Magnificent", "Glorious", "Exalted"]],
            [429, "Subtle", ["So delicate or precise as to be difficult to analyze or describe", "Understated", "Delicate", "Nuanced"]],
            [430, "Subversive", ["Seeking or intended to undermine an established system", "Rebellious", "Disruptive", "Seditious"]],
            [431, "Succinct", ["Briefly and clearly expressed", "Concise", "Brief", "Terse"]],
            [432, "Supercilious", ["Behaving or looking as though one thinks one is superior", "Arrogant", "Haughty", "Disdainful"]],
            [433, "Superficial", ["Existing or occurring at or on the surface", "Shallow", "Cursory", "Surface-level"]],
            [434, "Superfluous", ["Unnecessary, especially through being more than enough", "Excessive", "Redundant", "Unneeded"]],
            [435, "Surreptitious", ["Kept secret, especially because it would not be approved of", "Secret", "Stealthy", "Clandestine"]],
            [436, "Sycophant", ["Person who acts obsequiously toward someone important to gain advantage", "Flatterer", "Yes-man", "Toady"]],
            [437, "Tacit", ["Understood or implied without being stated", "Implicit", "Unspoken", "Implied"]],
            [438, "Taciturn", ["Reserved or uncommunicative in speech; saying little", "Quiet", "Reticent", "Silent"]],
            [439, "Tangible", ["Perceptible by touch; clear and definite", "Real", "Concrete", "Palpable"]],
            [440, "Tantamount", ["Equivalent in seriousness to; virtually the same as", "Equivalent", "Equal", "Identical"]],
            [441, "Tedious", ["Too long, slow, or dull; tiresome or monotonous", "Boring", "Monotonous", "Tiresome"]],
            [442, "Temerity", ["Excessive confidence or boldness; audacity", "Audacity", "Boldness", "Nerve"]],
            [443, "Temperate", ["Showing moderation or self-restraint", "Moderate", "Mild", "Restrained"]],
            [444, "Tenacious", ["Tending to keep a firm hold of something; clinging", "Persistent", "Determined", "Resolute"]],
            [445, "Terse", ["Sparing in the use of words; abrupt", "Brief", "Concise", "Curt"]],
            [446, "Timorous", ["Showing or suffering from nervousness, fear, or a lack of confidence", "Timid", "Fearful", "Shy"]],
            [447, "Tirade", ["Long, angry speech of criticism or accusation", "Harangue", "Rant", "Diatribe"]],
            [448, "Torpid", ["Mentally or physically inactive; lethargic", "Sluggish", "Lethargic", "Inactive"]],
            [449, "Tranquil", ["Free from disturbance; calm", "Peaceful", "Calm", "Serene"]],
            [450, "Transient", ["Lasting only for a short time; impermanent", "Temporary", "Fleeting", "Ephemeral"]],

            // LESSON 10 (451–500)
            [451, "Trepidation", ["Feeling of fear or agitation about something that may happen", "Fear", "Anxiety", "Apprehension"]],
            [452, "Trite", ["Overused and consequently of little import; lacking originality", "Banal", "Hackneyed", "Clichéd"]],
            [453, "Truculent", ["Eager or quick to argue or fight; aggressively defiant", "Aggressive", "Belligerent", "Hostile"]],
            [454, "Truncate", ["Shorten something by cutting off the top or the end", "Shorten", "Cut short", "Abbreviate"]],
            [455, "Turbulent", ["Characterized by conflict, disorder, or confusion", "Chaotic", "Stormy", "Unsettled"]],
            [456, "Ubiquitous", ["Present, appearing, or found everywhere", "Omnipresent", "Everywhere", "Pervasive"]],
            [457, "Unassuming", ["Not pretentious or arrogant; modest", "Modest", "Humble", "Unpretentious"]],
            [458, "Undermine", ["Erode the base or foundation of; lessen the effectiveness of", "Weaken", "Sabotage", "Subvert"]],
            [459, "Unequivocal", ["Leaving no doubt; unambiguous", "Clear", "Unambiguous", "Certain"]],
            [460, "Unprecedented", ["Never done or known before", "Unparalleled", "Novel", "Extraordinary"]],
            [461, "Unscrupulous", ["Having or showing no moral principles; not honest or fair", "Dishonest", "Corrupt", "Unprincipled"]],
            [462, "Untenable", ["Not able to be maintained or defended against attack or objection", "Indefensible", "Unsupportable", "Flawed"]],
            [463, "Urbane", ["Suave, courteous, and refined in manner", "Sophisticated", "Polished", "Cultured"]],
            [464, "Usurp", ["Take a position of power or importance illegally or by force", "Seize", "Take over", "Appropriate"]],
            [465, "Vacillate", ["Alternate or waver between different opinions or actions", "Waver", "Hesitate", "Fluctuate"]],
            [466, "Vapid", ["Offering nothing that is stimulating or challenging", "Bland", "Insipid", "Dull"]],
            [467, "Vehement", ["Showing strong feeling; forceful, passionate, or intense", "Passionate", "Forceful", "Fervent"]],
            [468, "Venerate", ["Regard with great respect; revere", "Revere", "Respect", "Honor"]],
            [469, "Veracity", ["Conformity to facts; accuracy", "Truthfulness", "Honesty", "Accuracy"]],
            [470, "Verbose", ["Using or expressed in more words than are needed", "Wordy", "Long-winded", "Loquacious"]],
            [471, "Vex", ["Make someone feel annoyed, frustrated, or worried", "Annoy", "Irritate", "Frustrate"]],
            [472, "Viable", ["Capable of working successfully; feasible", "Feasible", "Workable", "Practical"]],
            [473, "Vicarious", ["Experienced in the imagination through the feelings of another", "Indirect", "Secondhand", "Empathetic"]],
            [474, "Vigilant", ["Keeping careful watch for possible danger or difficulties", "Watchful", "Alert", "Attentive"]],
            [475, "Vilify", ["Speak or write about in an abusively disparaging manner", "Slander", "Defame", "Disparage"]],
            [476, "Vindicate", ["Clear someone of blame or suspicion", "Exonerate", "Justify", "Acquit"]],
            [477, "Virulent", ["Extremely severe or harmful in its effects; bitterly hostile", "Toxic", "Venomous", "Hostile"]],
            [478, "Vivacious", ["Attractively lively and animated", "Lively", "Animated", "Spirited"]],
            [479, "Volatile", ["Liable to change rapidly and unpredictably, especially for the worse", "Unpredictable", "Explosive", "Unstable"]],
            [480, "Voluminous", ["Occupying or containing much space; large in volume", "Massive", "Huge", "Copious"]],
            [481, "Voracious", ["Wanting or devouring great quantities of food or knowledge", "Insatiable", "Ravenous", "Greedy"]],
            [482, "Wary", ["Feeling or showing caution about possible dangers or problems", "Cautious", "Careful", "Circumspect"]],
            [483, "Whimsical", ["Playfully quaint or fanciful, especially in an appealing way", "Playful", "Fanciful", "Capricious"]],
            [484, "Wistful", ["Having or showing a feeling of vague or regretful longing", "Nostalgic", "Longing", "Melancholy"]],
            [485, "Zealous", ["Having or showing great energy or enthusiasm in pursuit of a cause", "Enthusiastic", "Passionate", "Fervent"]],
            [486, "Zenith", ["Time at which something is most powerful or successful", "Peak", "Summit", "Pinnacle"]],
            [487, "Acrimonious", ["Angry and bitter", "Bitter", "Hostile", "Caustic"]],
            [488, "Ameliorate", ["Make something bad or unsatisfactory better", "Improve", "Alleviate", "Enhance"]],
            [489, "Antiquated", ["Old-fashioned or outdated", "Outdated", "Obsolete", "Archaic"]],
            [490, "Apocryphal", ["Of doubtful authenticity, although widely circulated as being true", "Doubtful", "Fabricated", "Fictitious"]],
            [491, "Bellicose", ["Demonstrating aggression and willingness to fight", "Warlike", "Aggressive", "Belligerent"]],
            [492, "Cacophonous", ["Involving or producing a harsh, discordant mixture of sounds", "Discordant", "Harsh", "Jarring"]],
            [493, "Churlish", ["Rude in a mean-spirited and surly way", "Rude", "Surly", "Boorish"]],
            [494, "Dearth", ["Scarcity or lack of something", "Scarcity", "Shortage", "Deficiency"]],
            [495, "Ebullient", ["Cheerful and full of energy", "Exuberant", "Enthusiastic", "Bubbly"]],
            [496, "Fecundity", ["Ability to produce an abundance of offspring or new growth", "Fertility", "Productiveness", "Richness"]],
            [497, "Gainsay", ["Deny or contradict a fact or statement", "Deny", "Contradict", "Dispute"]],
            [498, "Harbinger", ["Person or thing that announces or signals the approach of another", "Forerunner", "Herald", "Omen"]],
            [499, "Inimical", ["Tending to obstruct or harm; unfriendly", "Hostile", "Harmful", "Adverse"]],
            [500, "Juggernaut", ["Huge, powerful, and overwhelming force or institution", "Steamroller", "Powerhouse", "Behemoth"]]
        ];

        // Build structured question bank with 25-word lesson tags (Lessons 1–20)
        const ALL_QUESTIONS = RAW_VOCAB.map(([id, word, correctPool]) => {
            const lesson = Math.ceil(id / 25);
            return {
                id,
                lesson,
                word,
                correctPool
            };
        });

        // Precompute distractor pool from all primary synonyms
        const ALL_PRIMARY_MEANINGS = ALL_QUESTIONS.map(q => q.correctPool[0]);

        // Application State
        let state = {
            lesson: "all",          // "all", "1".."20", or "missedOnly"
            mode: "instant",        // "instant", "exam", or "missed"
            filter: "all",          // "all", "unanswered", "missed"
            activeQuestions: [],    // Shuffled active questions with generated choices
            answers: {},            // { [questionId]: selectedIndex }
            examSubmitted: false,
            focusedIndex: 0,
            missedBank: {}          // { [questionId]: { id, word, lesson, primaryMeaning, synonyms, missCount, lastWrongChoice } }
        };

        // Load saved Missed Bank from localStorage if available
        try {
            const savedMissed = localStorage.getItem("ssat_missed_bank_v1");
            if (savedMissed) {
                state.missedBank = JSON.parse(savedMissed) || {};
            }
        } catch (e) {
            state.missedBank = {};
        }

        function saveMissedBank() {
            try {
                localStorage.setItem("ssat_missed_bank_v1", JSON.stringify(state.missedBank));
            } catch (e) {
                // Ignore storage quota errors in sandboxed iframes
            }
        }

        // Fisher-Yates shuffle helper
        function shuffleArray(arr) {
            const copy = [...arr];
            for (let i = copy.length - 1; i > 0; i--) {
                const j = Math.floor(Math.random() * (i + 1));
                [copy[i], copy[j]] = [copy[j], copy[i]];
            }
            return copy;
        }

        // Generate 5 shuffled choices (1 correct variant + 4 distinct distractors) for a question
        function buildChoicesForQuestion(q) {
            const correctText = q.correctPool[Math.floor(Math.random() * q.correctPool.length)];
            const forbidden = new Set(q.correctPool.map(s => s.toLowerCase()));

            const distractors = [];
            let attempts = 0;
            while (distractors.length < 4 && attempts < 120) {
                attempts++;
                const candidate = ALL_PRIMARY_MEANINGS[Math.floor(Math.random() * ALL_PRIMARY_MEANINGS.length)];
                const lower = candidate.toLowerCase();
                if (!forbidden.has(lower)) {
                    forbidden.add(lower);
                    distractors.push(candidate);
                }
            }

            const combined = [
                { text: correctText, isCorrect: true },
                ...distractors.map(text => ({ text, isCorrect: false }))
            ];
            const shuffled = shuffleArray(combined);
            const answerIndex = shuffled.findIndex(item => item.isCorrect);

            return {
                ...q,
                choices: shuffled.map(item => item.text),
                answerIndex
            };
        }

        // Return base list of questions for current lesson selection
        function getLessonQuestions() {
            if (state.lesson === "missedOnly") {
                const missedIds = new Set(Object.keys(state.missedBank).map(Number));
                const list = ALL_QUESTIONS.filter(q => missedIds.has(q.id));
                return list.length > 0 ? list : ALL_QUESTIONS.slice(0, 50);
            }
            if (state.lesson === "all") {
                return ALL_QUESTIONS;
            }
            const lessonNum = Number(state.lesson);
            return ALL_QUESTIONS.filter(q => q.lesson === lessonNum);
        }

        // Rebuild shuffled question list with fresh choices
        function prepareActiveQuestions(customSubset = null) {
            const source = customSubset || getLessonQuestions();
            const shuffledQuestions = shuffleArray(source);
            state.activeQuestions = shuffledQuestions.map(q => buildChoicesForQuestion(q));
            state.answers = {};
            state.examSubmitted = false;
            state.focusedIndex = 0;
        }

        // Record a missed word in the persistent Missed Words Bank
        function recordMissedWord(q, wrongChoiceText) {
            const existing = state.missedBank[q.id];
            state.missedBank[q.id] = {
                id: q.id,
                word: q.word,
                lesson: q.lesson,
                primaryMeaning: q.correctPool[0],
                synonyms: q.correctPool.join(", "),
                missCount: existing ? existing.missCount + 1 : 1,
                lastWrongChoice: wrongChoiceText
            };
            saveMissedBank();
        }

        // Show brief toast notification
        let toastTimer = null;
        function showToast(msg) {
            const banner = document.getElementById("toastBanner");
            if (!banner) return;
            banner.textContent = msg;
            banner.classList.remove("hidden");
            clearTimeout(toastTimer);
            toastTimer = setTimeout(() => {
                banner.classList.add("hidden");
            }, 2400);
        }

        // Switch between Instant Feedback, Exam Mode, and Missed Tab
        function setMode(newMode) {
            state.mode = newMode;

            const btnInstant = document.getElementById("btnModeInstant");
            const btnExam = document.getElementById("btnModeExam");
            const btnMissed = document.getElementById("btnModeMissed");

            const inactiveClass = "px-3 py-1.5 text-xs font-semibold rounded-lg transition text-slate-600 hover:text-slate-900 cursor-pointer";
            const activeClass = "px-3 py-1.5 text-xs font-semibold rounded-lg transition bg-white text-indigo-700 shadow-sm cursor-pointer";
            const activeMissedClass = "inline-flex items-center gap-1.5 px-3 py-1.5 text-xs font-semibold rounded-lg transition bg-white text-rose-700 shadow-sm cursor-pointer";
            const inactiveMissedClass = "inline-flex items-center gap-1.5 px-3 py-1.5 text-xs font-semibold rounded-lg transition text-slate-600 hover:text-rose-700 cursor-pointer";

            if (btnInstant) btnInstant.className = newMode === "instant" ? activeClass : inactiveClass;
            if (btnExam) btnExam.className = newMode === "exam" ? activeClass : inactiveClass;
            if (btnMissed) btnMissed.className = newMode === "missed" ? activeMissedClass : inactiveMissedClass;

            const missedTabSection = document.getElementById("missedTabSection");
            const questionsContainer = document.getElementById("questionsContainer");
            const emptyFilterState = document.getElementById("emptyFilterState");

            if (newMode === "missed") {
                if (missedTabSection) missedTabSection.classList.remove("hidden");
                if (questionsContainer) questionsContainer.classList.add("hidden");
                if (emptyFilterState) emptyFilterState.classList.add("hidden");
                renderAll();
                showToast("Viewing Missed Words Bank");
                return;
            }

            if (missedTabSection) missedTabSection.classList.add("hidden");
            if (questionsContainer) questionsContainer.classList.remove("hidden");

            prepareActiveQuestions();
            state.filter = "all";
            setFilter("all");
            renderAll();
            showToast(newMode === "exam" ? "Switched to Exam Mode" : "Switched to Instant Feedback");
        }

        // Set question visibility filter (all, unanswered, missed)
        function setFilter(filterName) {
            state.filter = filterName;
            const ids = {
                all: "filterAll",
                unanswered: "filterUnanswered",
                missed: "filterMissed"
            };
            Object.entries(ids).forEach(([key, elId]) => {
                const btn = document.getElementById(elId);
                if (!btn) return;
                if (key === filterName) {
                    btn.className = "px-2.5 py-1 text-xs font-semibold rounded-lg bg-slate-800 text-white transition cursor-pointer";
                } else {
                    btn.className = "px-2.5 py-1 text-xs font-semibold rounded-lg bg-slate-100 text-slate-600 hover:bg-slate-200 transition cursor-pointer";
                }
            });
            renderQuestions();
        }

        // Handle selecting an answer choice (A-E / 0-4)
        function selectOption(questionIdx, choiceIdx) {
            const q = state.activeQuestions[questionIdx];
            if (!q) return;

            state.focusedIndex = questionIdx;

            // In Instant Feedback mode, lock an already-answered question unless retried
            if (state.mode === "instant" && state.answers[q.id] !== undefined) {
                return;
            }
            if (state.mode === "exam" && state.examSubmitted) {
                return;
            }

            state.answers[q.id] = choiceIdx;

            if (state.mode === "instant" && choiceIdx !== q.answerIndex) {
                recordMissedWord(q, q.choices[choiceIdx]);
            }

            renderAll();
        }

        // Retry a single question card with freshly generated answer choices
        function retrySingleQuestion(questionIdx) {
            const current = state.activeQuestions[questionIdx];
            if (!current) return;

            const base = ALL_QUESTIONS.find(item => item.id === current.id) || current;
            const rebuilt = buildChoicesForQuestion(base);
            state.activeQuestions[questionIdx] = rebuilt;
            delete state.answers[base.id];
            state.focusedIndex = questionIdx;

            renderAll();
            showToast(`New choices generated for "${base.word}"`);
        }

        // Continue only the questions missed in the active round with fresh choices
        function continueMissedQuestions() {
            const missedInRound = state.activeQuestions
                .filter(q => state.answers[q.id] !== undefined && state.answers[q.id] !== q.answerIndex)
                .map(q => ALL_QUESTIONS.find(base => base.id === q.id) || q);

            if (missedInRound.length === 0) {
                showToast("No missed questions in this round!");
                return;
            }

            if (state.mode === "missed") {
                state.mode = "instant";
                const missedTabSection = document.getElementById("missedTabSection");
                if (missedTabSection) missedTabSection.classList.add("hidden");
            }

            prepareActiveQuestions(missedInRound);
            state.filter = "all";
            setFilter("all");
            renderAll();
            window.scrollTo({ top: 0, behavior: "smooth" });
            showToast(`Continuing ${missedInRound.length} missed word${missedInRound.length > 1 ? "s" : ""} with fresh choices`);
        }

        // Start a dedicated drill quiz using all words saved in the Missed Words Bank
        function startMissedOnlyQuiz() {
            const missedIds = Object.keys(state.missedBank).map(Number);
            if (missedIds.length === 0) {
                showToast("Your Missed Words Bank is empty!");
                return;
            }

            const subset = ALL_QUESTIONS.filter(q => missedIds.includes(q.id));
            state.lesson = "missedOnly";
            if (state.mode === "missed") {
                state.mode = "instant";
            }

            const btnInstant = document.getElementById("btnModeInstant");
            const btnExam = document.getElementById("btnModeExam");
            const btnMissed = document.getElementById("btnModeMissed");
            if (btnInstant) {
                btnInstant.className = "px-3 py-1.5 text-xs font-semibold rounded-lg transition bg-white text-indigo-700 shadow-sm cursor-pointer";
            }
            if (btnExam) {
                btnExam.className = "px-3 py-1.5 text-xs font-semibold rounded-lg transition text-slate-600 hover:text-slate-900 cursor-pointer";
            }
            if (btnMissed) {
                btnMissed.className = "inline-flex items-center gap-1.5 px-3 py-1.5 text-xs font-semibold rounded-lg transition text-slate-600 hover:text-rose-700 cursor-pointer";
            }

            const missedTabSection = document.getElementById("missedTabSection");
            const questionsContainer = document.getElementById("questionsContainer");
            const emptyFilterState = document.getElementById("emptyFilterState");
            if (missedTabSection) missedTabSection.classList.add("hidden");
            if (questionsContainer) questionsContainer.classList.remove("hidden");
            if (emptyFilterState) emptyFilterState.classList.add("hidden");

            document.getElementById("lessonBadge").textContent = `Missed Words Drill (${subset.length} word${subset.length > 1 ? "s" : ""})`;
            prepareActiveQuestions(subset);
            state.filter = "all";
            setFilter("all");
            renderAll();
            window.scrollTo({ top: 0, behavior: "smooth" });
            showToast(`Started Missed Words Drill (${subset.length} word${subset.length > 1 ? "s" : ""})`);
        }

        // Remove a single word from the Missed Words Bank
        function removeMissedWord(questionId) {
            delete state.missedBank[questionId];
            saveMissedBank();
            if (state.lesson === "missedOnly") {
                const remainingIds = Object.keys(state.missedBank).map(Number);
                if (remainingIds.length === 0) {
                    state.lesson = "all";
                    const selectEl = document.getElementById("lessonSelect");
                    if (selectEl) selectEl.value = "all";
                    document.getElementById("lessonBadge").textContent = "All Lessons (Words 1–500)";
                    prepareActiveQuestions();
                } else {
                    const subset = ALL_QUESTIONS.filter(q => remainingIds.includes(q.id));
                    prepareActiveQuestions(subset);
                }
            }
            renderAll();
            showToast("Marked word as learned");
        }

        // Clear all words from the Missed Words Bank
        function clearMissedBank() {
            state.missedBank = {};
            saveMissedBank();
            if (state.lesson === "missedOnly") {
                state.lesson = "all";
                const selectEl = document.getElementById("lessonSelect");
                if (selectEl) selectEl.value = "all";
                document.getElementById("lessonBadge").textContent = "All Lessons (Words 1–500)";
                prepareActiveQuestions();
            }
            renderAll();
            showToast("Cleared Missed Words Bank");
        }

        // Grade Exam Mode submission and record any missed words
        function submitExam() {
            state.examSubmitted = true;
            state.activeQuestions.forEach(q => {
                const chosen = state.answers[q.id];
                if (chosen !== undefined && chosen !== q.answerIndex) {
                    recordMissedWord(q, q.choices[chosen]);
                }
            });
            renderAll();
            window.scrollTo({ top: 0, behavior: "smooth" });
            showToast("Exam graded & missed words saved");
        }

        // Switch lesson from dropdown
        function changeLesson(lessonVal) {
            state.lesson = lessonVal;
            const badge = document.getElementById("lessonBadge");
            if (lessonVal === "all") {
                badge.textContent = "All Lessons (Words 1–500)";
            } else {
                const n = Number(lessonVal);
                const start = (n - 1) * 25 + 1;
                const end = n * 25;
                badge.textContent = `Lesson ${n} (Words ${start}–${end})`;
            }
            if (state.mode === "missed") {
                setMode("instant");
                return;
            }
            prepareActiveQuestions();
            state.filter = "all";
            setFilter("all");
            renderAll();
            showToast(`Loaded ${badge.textContent}`);
        }

        // Modals
        function openResetModal() {
            document.getElementById("resetModal").classList.remove("hidden");
        }
        function closeResetModal() {
            document.getElementById("resetModal").classList.add("hidden");
        }
        function openMissedModal() {
            renderMissedUI();
            document.getElementById("missedModal").classList.remove("hidden");
        }
        function closeMissedModal() {
            document.getElementById("missedModal").classList.add("hidden");
        }
        function confirmReset() {
            closeResetModal();
            resetTest(true);
        }
        function resetTest(notify = false) {
            if (state.lesson === "missedOnly" && Object.keys(state.missedBank).length === 0) {
                state.lesson = "all";
                const selectEl = document.getElementById("lessonSelect");
                if (selectEl) selectEl.value = "all";
                document.getElementById("lessonBadge").textContent = "All Lessons (Words 1–500)";
            }
            prepareActiveQuestions();
            state.filter = "all";
            setFilter("all");
            renderAll();
            window.scrollTo({ top: 0, behavior: "smooth" });
            if (notify) {
                showToast("Shuffled question order & generated fresh answer choices");
            }
        }

        // Render Missed Words Bank inline panel, Missed tab & modal
        function renderMissedUI() {
            const items = Object.values(state.missedBank).sort((a, b) => b.missCount - a.missCount);
            const count = items.length;

            const navBadge = document.getElementById("missedCountBadge");
            const mobileBadge = document.getElementById("missedCountMobile");
            const modalTotal = document.getElementById("modalMissedTotal");
            const tabTotal = document.getElementById("missedTabTotal");
            const inlinePanel = document.getElementById("inlineMissedPanel");
            const inlineTitleCount = document.getElementById("inlineMissedTitleCount");
            const inlineChips = document.getElementById("inlineMissedChips");
            const modalList = document.getElementById("missedModalList");
            const tabList = document.getElementById("missedTabList");

            if (navBadge) navBadge.textContent = count;
            if (mobileBadge) mobileBadge.textContent = count;
            if (modalTotal) modalTotal.textContent = count;
            if (tabTotal) tabTotal.textContent = count;

            if (count === 0) {
                inlinePanel.classList.add("hidden");
                const emptyMarkup = `
                    <div class="text-center py-10">
                        <p class="text-sm font-semibold text-slate-700">No missed words yet!</p>
                        <p class="text-xs text-slate-500 mt-1">Any question you miss during practice will automatically appear here for review.</p>
                    </div>
                `;
                if (modalList) modalList.innerHTML = emptyMarkup;
                if (tabList) tabList.innerHTML = emptyMarkup;
                return;
            }

            if (state.mode === "missed") {
                inlinePanel.classList.add("hidden");
            } else {
                inlinePanel.classList.remove("hidden");
            }
            inlineTitleCount.textContent = count;
            inlineChips.innerHTML = items.slice(0, 14).map(item => `
                <div class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-xl bg-white border border-rose-200 text-xs shadow-2xs">
                    <span class="font-bold text-slate-900">${item.word}</span>
                    <span class="text-slate-400">—</span>
                    <span class="text-slate-600">${item.primaryMeaning}</span>
                    ${item.missCount > 1 ? `<span class="ml-1 px-1.5 py-0.2 rounded-full text-[10px] font-bold bg-rose-100 text-rose-700">×${item.missCount}</span>` : ""}
                </div>
            `).join("") + (items.length > 14 ? `<button type="button" onclick="setMode('missed')" class="px-3 py-1.5 rounded-xl bg-rose-100 text-rose-800 text-xs font-semibold hover:bg-rose-200 cursor-pointer">+${items.length - 14} more</button>` : "");

            const cardsMarkup = items.map(item => `
                <div class="p-3.5 rounded-xl border border-slate-200 bg-slate-50/70 flex flex-col sm:flex-row sm:items-center justify-between gap-3">
                    <div>
                        <div class="flex items-center gap-2">
                            <span class="text-base font-bold text-slate-900">${item.word}</span>
                            <span class="px-2 py-0.5 text-[11px] font-semibold rounded-md bg-slate-200 text-slate-700">Lesson ${item.lesson}</span>
                            <span class="px-2 py-0.5 text-[11px] font-semibold rounded-md bg-rose-100 text-rose-700">Missed ${item.missCount}×</span>
                        </div>
                        <p class="text-xs text-slate-700 mt-1"><span class="font-semibold text-emerald-700">Synonyms:</span> ${item.synonyms}</p>
                        ${item.lastWrongChoice ? `<p class="text-[11px] text-slate-500 mt-0.5">Last wrong pick: <span class="line-through text-rose-600">${item.lastWrongChoice}</span></p>` : ""}
                    </div>
                    <button type="button" onclick="removeMissedWord(${item.id})" class="self-start sm:self-center shrink-0 px-3 py-1.5 text-xs font-semibold rounded-xl bg-emerald-50 hover:bg-emerald-100 text-emerald-700 border border-emerald-200 transition cursor-pointer">
                        Got It ✓
                    </button>
                </div>
            `).join("");

            if (modalList) modalList.innerHTML = cardsMarkup;
            if (tabList) tabList.innerHTML = cardsMarkup;
        }

        // Render all question cards
        function renderQuestions() {
            const container = document.getElementById("questionsContainer");
            const emptyState = document.getElementById("emptyFilterState");
            if (state.mode === "missed") {
                container.classList.add("hidden");
                emptyState.classList.add("hidden");
                return;
            }
            container.classList.remove("hidden");
            const letters = ["A", "B", "C", "D", "E"];
            const revealAnswers = state.mode === "instant" || state.examSubmitted;

            let visibleCount = 0;
            const htmlParts = [];

            state.activeQuestions.forEach((q, idx) => {
                const chosen = state.answers[q.id];
                const isAnswered = chosen !== undefined;
                const isCorrect = isAnswered && chosen === q.answerIndex;
                const isMissed = isAnswered && chosen !== q.answerIndex && revealAnswers;

                if (state.filter === "unanswered" && isAnswered) return;
                if (state.filter === "missed" && !isMissed) return;

                visibleCount++;
                const isFocused = idx === state.focusedIndex;

                let statusBadge = `<span class="text-xs font-medium text-slate-400">Lesson ${q.lesson}</span>`;
                if (revealAnswers && isAnswered) {
                    if (isCorrect) {
                        statusBadge = `<span class="inline-flex items-center px-2.5 py-0.5 rounded-full text-xs font-semibold bg-emerald-100 text-emerald-800">Correct</span>`;
                    } else {
                        statusBadge = `
                            <div class="flex items-center gap-2">
                                <span class="inline-flex items-center px-2.5 py-0.5 rounded-full text-xs font-semibold bg-rose-100 text-rose-800">Incorrect</span>
                                ${state.mode === "instant" ? `<button type="button" onclick="retrySingleQuestion(${idx})" class="px-2.5 py-0.5 rounded-full text-xs font-semibold bg-indigo-50 hover:bg-indigo-100 text-indigo-700 border border-indigo-200 transition cursor-pointer">Try Again</button>` : ""}
                            </div>
                        `;
                    }
                } else if (isAnswered) {
                    statusBadge = `<span class="inline-flex items-center px-2.5 py-0.5 rounded-full text-xs font-semibold bg-indigo-100 text-indigo-800">Selected ${letters[chosen]}</span>`;
                }

                const optionsHtml = q.choices.map((choiceText, cIdx) => {
                    let btnClass = "border-slate-200 bg-white hover:bg-slate-50 hover:border-slate-300 text-slate-800";
                    let pillClass = "bg-slate-100 text-slate-700 border-slate-200";

                    if (revealAnswers && isAnswered) {
                        if (cIdx === q.answerIndex) {
                            btnClass = "border-emerald-500 bg-emerald-50/90 text-emerald-950 font-semibold";
                            pillClass = "bg-emerald-600 text-white border-emerald-600";
                        } else if (cIdx === chosen) {
                            btnClass = "border-rose-500 bg-rose-50/90 text-rose-950";
                            pillClass = "bg-rose-600 text-white border-rose-600";
                        } else {
                            btnClass = "border-slate-200/70 bg-slate-50/50 text-slate-400";
                            pillClass = "bg-slate-100 text-slate-400 border-slate-200";
                        }
                    } else if (isAnswered && cIdx === chosen) {
                        btnClass = "border-indigo-600 bg-indigo-50/80 text-indigo-950 font-semibold";
                        pillClass = "bg-indigo-600 text-white border-indigo-600";
                    }

                    return `
                        <button type="button" onclick="selectOption(${idx}, ${cIdx})" class="w-full text-left px-3.5 py-2.5 rounded-xl border transition flex items-center gap-3 cursor-pointer ${btnClass}">
                            <span class="w-7 h-7 rounded-lg border text-xs font-bold flex items-center justify-center shrink-0 ${pillClass}">
                                ${letters[cIdx]}
                            </span>
                            <span class="text-sm">${choiceText}</span>
                        </button>
                    `;
                }).join("");

                htmlParts.push(`
                    <article onclick="state.focusedIndex = ${idx}" class="bg-white rounded-2xl border ${isFocused ? "border-indigo-300" : "border-slate-200"} p-4 sm:p-5 shadow-2xs transition">
                        <div class="flex items-center justify-between gap-3 mb-3.5">
                            <div class="flex items-baseline gap-2.5">
                                <span class="text-xs font-bold uppercase tracking-wider text-slate-400">Q${String(idx + 1).padStart(2, "0")}</span>
                                <h3 class="font-serif text-xl sm:text-2xl font-bold text-slate-900 tracking-tight">${q.word}</h3>
                            </div>
                            ${statusBadge}
                        </div>
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
                            ${optionsHtml}
                        </div>
                    </article>
                `);
            });

            if (visibleCount === 0) {
                container.innerHTML = "";
                emptyState.classList.remove("hidden");
            } else {
                emptyState.classList.add("hidden");
                container.innerHTML = htmlParts.join("");
            }
        }

        // Update stats, progress bar, exam banners & summary card
        function updateStatsAndUI() {
            const total = state.activeQuestions.length;
            const answeredIds = Object.keys(state.answers);
            const answeredCount = answeredIds.length;

            let correctCount = 0;
            let missedInRoundCount = 0;

            state.activeQuestions.forEach(q => {
                const chosen = state.answers[q.id];
                if (chosen !== undefined) {
                    if (chosen === q.answerIndex) {
                        correctCount++;
                    } else {
                        missedInRoundCount++;
                    }
                }
            });

            const revealAnswers = state.mode === "instant" || state.examSubmitted;

            document.getElementById("statAnswered").textContent = `${answeredCount} / ${total}`;
            document.getElementById("statScore").textContent = revealAnswers ? `${correctCount}` : "Hidden";
            document.getElementById("statAccuracy").textContent =
                revealAnswers && answeredCount > 0 ? `${Math.round((correctCount / answeredCount) * 100)}%` : "—";

            const pct = total > 0 ? Math.round((answeredCount / total) * 100) : 0;
            document.getElementById("progressBar").style.width = `${pct}%`;

            // Continue Missed button in header
            const btnContinueMissed = document.getElementById("btnContinueMissed");
            const missedQueueCount = document.getElementById("missedQueueCount");
            if (revealAnswers && missedInRoundCount > 0) {
                btnContinueMissed.classList.remove("hidden");
                missedQueueCount.textContent = missedInRoundCount;
            } else {
                btnContinueMissed.classList.add("hidden");
            }

            // Exam banners
            const examBanner = document.getElementById("examSubmitBanner");
            const bottomSubmit = document.getElementById("bottomSubmitWrapper");
            if (state.mode === "exam" && !state.examSubmitted) {
                examBanner.classList.remove("hidden");
                bottomSubmit.classList.remove("hidden");
            } else {
                examBanner.classList.add("hidden");
                bottomSubmit.classList.add("hidden");
            }

            // Summary card
            const summaryCard = document.getElementById("resultsSummary");
            const btnRetrySummary = document.getElementById("btnRetryMissedSummary");
            if ((state.mode === "exam" && state.examSubmitted) || (state.mode === "instant" && answeredCount === total && total > 0)) {
                const scorePct = Math.round((correctCount / total) * 100);
                document.getElementById("summaryHeadline").textContent = `You scored ${correctCount} / ${total} (${scorePct}%)`;
                document.getElementById("summaryMessage").textContent =
                    missedInRoundCount > 0
                        ? `You missed ${missedInRoundCount} word${missedInRoundCount > 1 ? "s" : ""}. They have been saved to your Missed Bank for review.`
                        : "Outstanding! You answered every word in this round accurately.";
                summaryCard.classList.remove("hidden");
                if (Object.keys(state.missedBank).length > 0) {
                    btnRetrySummary.classList.remove("hidden");
                } else {
                    btnRetrySummary.classList.add("hidden");
                }
            } else {
                summaryCard.classList.add("hidden");
            }
        }

        function renderAll() {
            renderMissedUI();
            renderQuestions();
            updateStatsAndUI();
        }

        // Keyboard shortcuts (A–E or 1–5 to answer focused question, Escape to close modals)
        document.addEventListener("keydown", (e) => {
            if (e.key === "Escape") {
                closeResetModal();
                closeMissedModal();
                return;
            }

            if (["INPUT", "SELECT", "TEXTAREA"].includes(document.activeElement.tagName)) return;

            const key = e.key.toUpperCase();
            const map = { A: 0, B: 1, C: 2, D: 3, E: 4, "1": 0, "2": 1, "3": 2, "4": 3, "5": 4 };
            if (map[key] !== undefined) {
                selectOption(state.focusedIndex, map[key]);
            }
        });

        // Backdrop click handlers for modals
        const resetModalEl = document.getElementById("resetModal");
        if (resetModalEl) {
            resetModalEl.addEventListener("click", (e) => {
                if (e.target === resetModalEl) closeResetModal();
            });
        }
        const missedModalEl = document.getElementById("missedModal");
        if (missedModalEl) {
            missedModalEl.addEventListener("click", (e) => {
                if (e.target === missedModalEl) closeMissedModal();
            });
        }

        // Initialize application immediately
        prepareActiveQuestions();
        renderAll();

        // Register inlined Web App Manifest & Offline Service Worker when hosted over HTTPS/localhost
        (function setupPWA() {
            const manifest = {
                name: "SSAT Upper Level Synonym Test",
                short_name: "SSAT Vocab",
                start_url: ".",
                display: "standalone",
                background_color: "#f8fafc",
                theme_color: "#4f46e5",
                icons: [
                    {
                        src: "data:image/svg+xml,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'><rect width='100' height='100' rx='22' fill='%234f46e5'/><text x='50' y='64' font-family='Arial,sans-serif' font-size='44' font-weight='bold' text-anchor='middle' fill='white'>SV</text></svg>",
                        sizes: "192x192",
                        type: "image/svg+xml",
                        purpose: "any maskable"
                    }
                ]
            };

            try {
                const manifestBlob = new Blob([JSON.stringify(manifest)], { type: "application/manifest+json" });
                const manifestUrl = URL.createObjectURL(manifestBlob);
                const link = document.createElement("link");
                link.rel = "manifest";
                link.href = manifestUrl;
                document.head.appendChild(link);
            } catch (e) {
                // Ignore if blocked in preview sandbox
            }

            if ("serviceWorker" in navigator && (location.protocol === "https:" || location.hostname === "localhost")) {
                const swCode = `
                    const CACHE_NAME = 'ssat-vocab-v1';
                    self.addEventListener('install', (e) => {
                        e.waitUntil(caches.open(CACHE_NAME).then((cache) => cache.addAll([self.location.href])));
                        self.skipWaiting();
                    });
                    self.addEventListener('activate', (e) => {
                        e.waitUntil(self.clients.claim());
                    });
                    self.addEventListener('fetch', (e) => {
                        e.respondWith(caches.match(e.request).then((res) => res || fetch(e.request)));
                    });
                `;
                try {
                    const swBlob = new Blob([swCode], { type: "application/javascript" });
                    const swUrl = URL.createObjectURL(swBlob);
                    navigator.serviceWorker.register(swUrl).catch(() => {});
                } catch (e) {
                    // Ignore in restricted environments
                }
            }
        })();
    </script>
</body>
</html>

