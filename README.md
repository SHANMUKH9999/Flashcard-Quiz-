import React, { useEffect, useState, useCallback } from "react";

// FlashcardQuizApp - single-file React component
// - Default-exported component ready to paste into a React project (Create React App / Vite)
// - Uses Tailwind CSS classes for styling (no Tailwind import required here; add Tailwind to your project for styles)
// - Stores flashcards in localStorage under key 'flashcards_v1' for persistence

export default function FlashcardQuizApp() {
  const STORAGE_KEY = "flashcards_v1";

  const sampleCards = [
    { id: generateId(), question: "What is HTML?", answer: "A markup language for structuring web pages." },
    { id: generateId(), question: "What does CSS stand for?", answer: "Cascading Style Sheets - used for styling web pages." },
    { id: generateId(), question: "What is JavaScript used for?", answer: "Adding interactivity to web pages and web apps." },
  ];

  const [cards, setCards] = useState(() => {
    try {
      const raw = localStorage.getItem(STORAGE_KEY);
      return raw ? JSON.parse(raw) : sampleCards;
    } catch (e) {
      return sampleCards;
    }
  });
  const [index, setIndex] = useState(0);
  const [showAnswer, setShowAnswer] = useState(false);

  const [isModalOpen, setIsModalOpen] = useState(false);
  const [editingCard, setEditingCard] = useState(null); // null => creating
  const [formQuestion, setFormQuestion] = useState("");
  const [formAnswer, setFormAnswer] = useState("");

  useEffect(() => {
    localStorage.setItem(STORAGE_KEY, JSON.stringify(cards));
    // clamp index
    if (cards.length === 0) {
      setIndex(0);
    } else if (index >= cards.length) {
      setIndex(cards.length - 1);
    }
  }, [cards]);

  useEffect(() => {
    setShowAnswer(false);
  }, [index]);

  // keyboard navigation
  const onKey = useCallback((e) => {
    if (e.key === "ArrowRight") next();
    if (e.key === "ArrowLeft") prev();
    if (e.key === " ") setShowAnswer((s) => !s); // space toggles answer
  }, [index, cards]);

  useEffect(() => {
    window.addEventListener("keydown", onKey);
    return () => window.removeEventListener("keydown", onKey);
  }, [onKey]);

  function next() {
    setIndex((i) => (cards.length === 0 ? 0 : (i + 1) % cards.length));
  }
  function prev() {
    setIndex((i) => (cards.length === 0 ? 0 : (i - 1 + cards.length) % cards.length));
  }

  function openCreate() {
    setEditingCard(null);
    setFormQuestion("");
    setFormAnswer("");
    setIsModalOpen(true);
  }

  function openEdit(card) {
    setEditingCard(card);
    setFormQuestion(card.question);
    setFormAnswer(card.answer);
    setIsModalOpen(true);
  }

  function saveCard(e) {
    e.preventDefault();
    const q = formQuestion.trim();
    const a = formAnswer.trim();
    if (!q || !a) return alert("Please provide both question and answer.");

    if (editingCard) {
      // update
      setCards((prev) => prev.map((c) => (c.id === editingCard.id ? { ...c, question: q, answer: a } : c)));
      setIsModalOpen(false);
    } else {
      // create
      const newCard = { id: generateId(), question: q, answer: a };
      setCards((prev) => [...prev, newCard]);
      setIndex(cards.length); // move to new card
      setIsModalOpen(false);
    }
  }

  function deleteCard(cardId) {
    if (!confirm("Delete this card?")) return;
    setCards((prev) => prev.filter((c) => c.id !== cardId));
  }

  function resetSample() {
    if (!confirm("Reset to sample cards? This will replace your current set.")) return;
    setCards(sampleCards.map((c) => ({ ...c, id: generateId() })));
    setIndex(0);
  }

  const current = cards[index];

  return (
    <div className="min-h-screen flex items-center justify-center bg-slate-50 p-6">
      <div className="w-full max-w-3xl bg-white rounded-2xl shadow-lg p-6">
        <header className="flex items-center justify-between mb-4">
          <h1 className="text-2xl font-semibold">Flashcard Quiz App</h1>

          <div className="flex items-center gap-2">
            <button
              className="px-3 py-1 border rounded hover:bg-slate-50"
              onClick={openCreate}
              title="Add new card"
            >
              + Add
            </button>
            <button className="px-3 py-1 border rounded hover:bg-slate-50" onClick={resetSample}>
              Reset Sample
            </button>
          </div>
        </header>

        <main className="grid grid-cols-1 md:grid-cols-3 gap-4">
          <section className="col-span-2">
            <div className="flex flex-col items-stretch gap-3">
              <div className="bg-gradient-to-br from-white to-slate-50 rounded-xl p-6 min-h-[180px] flex flex-col justify-between border">
                {current ? (
                  <>
                    <div>
                      <div className="text-sm text-slate-500 mb-2">Card {index + 1} of {cards.length}</div>
                      <div className="text-xl font-medium">Q: {current.question}</div>
                    </div>

                    <div className="mt-4 flex items-center justify-between">
                      <div className="flex gap-2">
                        <button
                          className="px-3 py-1 border rounded"
                          onClick={() => setShowAnswer((s) => !s)}
                        >
                          {showAnswer ? "Hide Answer" : "Show Answer"}
                        </button>

                        <button
                          className="px-3 py-1 border rounded"
                          onClick={() => openEdit(current)}
                        >
                          Edit
                        </button>

                        <button className="px-3 py-1 border rounded text-red-600" onClick={() => deleteCard(current.id)}>
                          Delete
                        </button>
                      </div>

                      <div className="text-sm text-slate-500">Tip: ← → to navigate · Space toggles answer</div>
                    </div>

                    {showAnswer && (
                      <div className="mt-4 p-4 rounded bg-slate-100 border text-slate-800">A: {current.answer}</div>
                    )}
                  </>
                ) : (
                  <div className="text-center text-slate-500">No cards. Create one to get started.</div>
                )}
              </div>

              <div className="flex items-center gap-2">
                <button className="flex-1 px-4 py-2 border rounded" onClick={prev}>
                  ← Previous
                </button>
                <button className="flex-1 px-4 py-2 border rounded" onClick={next}>
                  Next →
                </button>
              </div>
            </div>
          </section>

          <aside className="col-span-1">
            <div className="border rounded-xl p-4 h-full bg-white">
              <h2 className="font-medium mb-3">All Cards</h2>

              <div className="space-y-3 max-h-[380px] overflow-auto">
                {cards.map((c, i) => (
                  <div
                    key={c.id}
                    className={`p-3 rounded cursor-pointer border ${i === index ? "bg-slate-100" : "hover:bg-slate-50"}`}
                    onClick={() => setIndex(i)}
                  >
                    <div className="text-sm text-slate-600 truncate">{c.question}</div>
                    <div className="text-xs text-slate-400">{c.answer}</div>
                  </div>
                ))}

                {cards.length === 0 && <div className="text-sm text-slate-500">No cards yet — add one!</div>}
              </div>
            </div>
          </aside>
        </main>

        {/* Modal for add/edit */}
        {isModalOpen && (
          <div className="fixed inset-0 flex items-center justify-center z-50">
            <div className="absolute inset-0 bg-black/40" onClick={() => setIsModalOpen(false)} />
            <form
              onSubmit={saveCard}
              className="relative bg-white rounded-2xl shadow-xl p-6 w-full max-w-lg z-10"
            >
              <h3 className="text-lg font-medium mb-3">{editingCard ? "Edit Card" : "Add Card"}</h3>

              <label className="block text-sm mb-2">Question</label>
              <textarea
                value={formQuestion}
                onChange={(e) => setFormQuestion(e.target.value)}
                rows={3}
                className="w-full border rounded p-2 mb-3"
              />

              <label className="block text-sm mb-2">Answer</label>
              <textarea
                value={formAnswer}
                onChange={(e) => setFormAnswer(e.target.value)}
                rows={3}
                className="w-full border rounded p-2 mb-4"
              />

              <div className="flex justify-end gap-2">
                <button type="button" className="px-3 py-1 border rounded" onClick={() => setIsModalOpen(false)}>
                  Cancel
                </button>
                <button type="submit" className="px-4 py-1 rounded bg-slate-800 text-white">
                  Save
                </button>
              </div>
            </form>
          </div>
        )}

        <footer className="mt-6 text-xs text-slate-500 text-right">Saved locally in your browser (localStorage)</footer>
      </div>
    </div>
  );
}

// small helper for id
function generateId() {
  return Math.random().toString(36).slice(2, 9);
}
