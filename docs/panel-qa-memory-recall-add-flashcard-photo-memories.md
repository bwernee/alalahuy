# Panel Q&A — Memory Recall, Add Flashcard, Photo Memories

Reference paths (ALALA codebase):

- Memory Recall: `src/app/pages/memory-recall-challenge/memory-recall-challenge.page.ts`
- Add Flashcard: `src/app/add-flashcard/add-flashcard.page.ts`
- Photo Memories: `src/app/pages/photo-memories/photo-memories.page.ts`

---

## Part A — Questions

### Memory Recall Challenge

1. Unsa ang sunod-sunod nga phases sa duwa gikan pag-abli hangtod result?
2. Asa sa code gihimo ang transition gikan study ngadto distraction? Gikan distraction ngadto recall?
3. Unsay kalainan sa **study timer** ug **recall timer** — dunay ba fixed seconds sa study?
4. Giunsa pag-build ang **6 ka recall cards** (pila gikan study, pila distractor)?
5. Giunsa pag-compute ang **score** ug **falseSelections** human og Submit?
6. Unsay formula sa **percentage** / **recallPercent** / **retentionRate**?
7. Ang **totalTime** sa saved session — gikan diin hangtod diin sa UI?
8. Unsay sulod sa **`items`** array sa **`buildSessionData()`** ug ngano dunay **`durationSeconds`** matag row?
9. Unsay **`category`** string nga gi-save para ma-filter sa Progress?
10. Ngano dunay **distraction task** (color match) — unsay purpose ana clinically o UX?
11. Unsa mahitabo kung tap ka ug sayop nga color sa distraction — pila ka seconds ang feedback?
12. Pila ka milliseconds ang delay gikan Submit ngadto **`phase = 'result'`**?
13. Unsay papel sa **`ConfirmService`** sa opening sa duwa?
14. Perfect vs dili perfect — unsay kalainan sa result UI (highlight)?

### Add Flashcard

1. Unsay masundan ang forma gikan **`ngOnInit`** — unsay mga query param nga supported (edit, default category, `from`)?
2. Giunsa pag-validate ang bag-ong image (format, max size)?
3. Unsay kalainan sa flow sa **take photo** vs **gallery** — aduna bay parehong confirmation step?
4. Pila ka **seconds** ang maximum recording — asa ma-verify sa code?
5. Unsay frequency sa **`setInterval`** nga nag-update sa recording clock?
6. Unsay mahitabo sa **`ionViewWillLeave`** kung nag-record pa ang user?
7. Giunsa pag-flow ang **save**: Firebase una ba o localStorage una?
8. Ngano **`queueMicrotask`** para **`saveToLocalStorage`** human ma-save sa Firebase?
9. Unsay kalainan **create** vs **update** flashcard sa **`saveFlashcard()`**?
10. Human og successful save — unsay mosunod (loading dismiss → modal → navigation)?
11. Giunsa mahibal-an ang destination sa **`navigateBack()`** (people vs objects vs places vs custom)?
12. Unsay pasabot sa **`MAX_FIREBASE_SRC_BYTES`** ug unsay mahitabo kung lapas?

### Photo Memories

1. Asa gikan ang lista sa cards — **Firebase lang** ba o na-merge gihapon sa local?
2. Giunsa pag-sort ang cards human **`loadAll()`**?
3. Unsay **`origin`** sa **`UnifiedCard`** ug ngano importante kini sa edit/delete?
4. Giunsa pag-handle ang **custom category name** kung ang Firestore category kay `'custom-category'`?
5. Unsay pag-link gikan Photo Memories padung **Add Flashcard** (`goToAddFlashcard`)?
6. Giunsa pag-move sa carousel (**prev/next**) ug swipe — dunay minimum swipe distance?
7. Edit card: unsay branches kung **`origin.kind === 'firebase'`** vs **`builtin`**?
8. Delete flow: unsay mosunod human **`performDelete`** — pila ka **`ms`** ang **`await`** human delete loop?
9. Ngano dunay **`setTimeout` 60000 ms** human delete — unsay gihinumdoman?
10. Unsay purpose sa window events **`flashcard-added`** ug **`flashcard-deleted`**?
11. Empty state vs dunay cards — unsay nag-set sa **`idx`** sa **`ngOnInit`** / **`ionViewWillEnter`**?

### Cross-cutting

1. Asa common ang **`FirebaseService`** para ma-save / ma-read flashcards?
2. Giunsa pag-maintain ang patient mode ug unsay i-listen sa Photo Memories?
3. Unsay advantage sa pag-save session sa Progress (**`saveGameSession`**) para Memory Recall vs static content sa Photo Memories?

---

## Part B — Answers

### Memory Recall Challenge

**1.** Order: `study` → `distraction` → `recall` → `result`. Driven by `phase` and `*ngIf` in the HTML template.

**2.** Study → distraction: `doneStudying()` sets `phase = 'distraction'`. Distraction → recall: correct pick in `onCalmColorPick()` → ~900 ms feedback → `setTimeout(..., 900)` → `goToRecall()` sets `phase = 'recall'` and calls `buildRecallDeck()`.

**3.** Study has **no** fixed countdown in code (user-paced). Analytics “total time” uses **`recallStartedAtMs`** from `goToRecall()` until submit (`buildSessionData()`).

**4.** `buildRecallDeck()`: **3** cards from `studyCards` + **3** distractors from `imagePool` not in the study set; then shuffled into **6** cards.

**5.** `score` = count of selected cards whose image path is in `studyCards`. `falseSelections` = count of selected cards that are **not** in `studyCards` (wrong picks among the selected three).

**6.** `recallPercent` = `Math.round((score / studyCards.length) * 100)`. Getter **`retentionRate`** returns the same value as `recallPercent` in this design.

**7.** `totalTime` / `totalTimeSeconds` in saved data = **recall phase only**: from `recallStartedAtMs` when entering recall until `buildSessionData()` runs after submit.

**8.** `items`: one row per studied image — `correctAnswer` (label from filename), `selectedAnswer` `'Selected'` / `'Not selected'`, `isCorrect` if that study image was chosen. Each row’s `durationSeconds` is **`perItemSeconds`** = total recall seconds ÷ `studyCards.length` (**equal split**, not per-card stopwatch).

**9.** `'memory-recall-challenge'` in `buildSessionData()`.

**10.** UX / cognitive design: short **delayed recall** gap between encoding (study) and retrieval (recall); calming step (color match). Analytics: `distractionCompleted`, `distractionType`.

**11.** Wrong color: feedback clears after **`1500 ms`** (`setTimeout`) — wrong highlight and message reset.

**12.** **`900 ms`** delay after encouragement feedback, then `phase = 'result'` and `ProgressPage.saveGameSession(...)`.

**13.** `presentReadyIntroModal()` uses **`ConfirmService.confirm`** (“Ready?”). Cancel → leave to Brain Games; Start → `startNewRound()`.

**14.** Perfect: all three answer thumbnails use strong green styling (`result-review-card--perfect`). Not perfect: `studyImageWasPicked()` — green styling for study images the user **did** select; amber (`--missed`) for study images they **did not** select.

---

### Add Flashcard

**1.** `ngOnInit` reads router state and query snapshot: `defaultCategoryId`, `defaultCategory` (builtin), `editCardId`, `editLabel`, `editImage`, `editAudio`, `editDuration`, `from === 'category-match'`; may call `loadExistingCardData()` in edit mode.

**2.** `validateSelectedImageDataUrl()`: must be an image data URL; block video MIME; **PNG/JPEG** only; estimated size ≤ **5 MB** (`MAX_IMAGE_BYTES`).

**3.** `takePhoto()` and `selectImage()` both call `handleNewImageCandidate()`. User confirms via **`confirmPendingImage()`** / **`cancelPendingImage()`** (`pendingImage`, `isImageConfirmOpen`).

**4.** Max recording **60 seconds** — `MAX_RECORDING_TIME` / check `elapsed >= MAX_RECORDING_TIME` in the recording interval.

**5.** **`250 ms`** — `setInterval` updates `recordingTime`.

**6.** `ionViewWillLeave`: **`autoStopAndSaveRecording()`** if still recording so audio isn’t dropped.

**7.** **Firebase first** (`createFlashcard` / `updateStructuredFlashcard`), then **`queueMicrotask(() => saveToLocalStorage(...))`** so local writes don’t block the UI.

**8.** Local JSON/base64 can be heavy on low-end devices; deferring avoids freezing before success modal.

**9.** If `isEditMode && editCardId` → **`updateStructuredFlashcard`**; else → **`createFlashcard`**.

**10.** `dismissSavingLoading()` → **`presentFlashcardSavedModal()`** (“Saved!”) → on OK → **`navigateBack()`**.

**11.** `navigateBack()`: if a modal is top → dismiss; else route by builtin category to `/people`, `/objects`, `/places`, or custom `/category/:id`, else `/`.

**12.** **`MAX_FIREBASE_SRC_BYTES`** caps Firestore field size for `src`; oversized uploads fail — user sees toast to use a smaller image.

---

### Photo Memories

**1.** `loadAll()` fills `cards` from **`getGameFlashcardsOnce()`** (Firebase) with image + label filter. Helper **`readBuiltin()`** exists in the file but is **not** used inside `loadAll()` in the current flow.

**2.** Sorted by **`createdAt`** descending (newest first).

**3.** **`origin`** (`firebase` | `builtin` | `custom`) chooses update/delete path (Firebase vs localStorage keys).

**4.** If `category === 'custom-category'` and `categoryId` is set, resolve display name from categories stored under `CATEGORIES_KEY` (user-scoped in logic elsewhere).

**5.** **`goToAddFlashcard()`** → `router.navigate(['/add-flashcard'], { queryParams: { from: 'category-match' } })` (query name reused from existing flows).

**6.** **`prev()` / `next()`** — circular **`idx`**. In detail modal, horizontal swipe must exceed **`minSwipeDistance` (50 px)**.

**7.** **`origin.kind === 'firebase'`** → `updateFlashcard`. **`builtin`** → update corresponding `peopleCards`/`placesCards`/`objectsCards` localStorage (uid-scoped key).

**8.** After the delete loop, **`await new Promise(r => setTimeout(r, 100))`** — **100 ms** pause before UI verification.

**9.** **`setTimeout(..., 60000)`** clears IDs from **`deletedCardIds`** — bookkeeping for duplicate/racy events, not a user-visible 60 s lock.

**10.** **`flashcard-added`** / **`flashcard-deleted`** trigger **`loadAll()`** and index/detail adjustments so the gallery stays in sync when other screens add/remove cards.

**11.** **`ngOnInit`**: if `cards.length > 0`, **`idx = 0`**. **`ionViewWillEnter`**: **`loadAll()`**, try to keep the same card id as before; if empty, **`idx = -1`**.

---

### Cross-cutting

**1.** **`FirebaseService`** centralizes flashcard CRUD and session save paths used by these features.

**2.** **`patientMode`** from `localStorage`; window event **`patientMode-changed`** updates `isPatientMode` (e.g. guards like delete when patient mode on current card actions).

**3.** Memory Recall writes structured **game sessions** (`saveGameSession`) with metrics (`delayedRecallPercent`, `items`, etc.). Photo Memories is primarily **browse/edit/delete** over memories — not the same per-round session metric pipeline.

---

## Optional: Memory Recall flow table (timings)

| Step | Notes | Approx. lines (`memory-recall-challenge.page.ts`) |
|------|--------|---------------------------------------------------|
| Enter page | `ionViewWillEnter` → `resetToReadyScreen` + `presentReadyIntroModal` | 126–129, 185–209 |
| Start round | `startNewRound` → `pickUniqueImages`, `setupDistraction` | 215–237 |
| Study → distraction | `doneStudying` | 240–248 |
| Correct color | Feedback 900 ms → `goToRecall` after 900 ms | 273–279 |
| Wrong color | Clear after 1500 ms | 289–294 |
| Recall timer start | `recallStartedAtMs` in `goToRecall` | 311–318 |
| Submit → result | Feedback 1200 ms possible + **900 ms** then `phase = 'result'` + save | 403–413 |

---

*Generated for ALALA panel preparation. Update line references if files change.*
