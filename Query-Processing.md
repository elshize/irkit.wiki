# Term at a Time

```cpp
template<class T>
// requires ScoredPostingList<T>
taat(span<T> postings);

template<class T, class F>
// requires UnscoredPostingList<T> && TermScoreFn<F>
taat(span<T> postings, span<F> score_fn);
```

# Document at a Time

```cpp
template<class T>
// requires ScoredPostingList<T>
daat(span<T> postings);

template<class T, class F>
// requires UnscoredPostingList<T> && TermScoreFn<F>
daat(span<T> postings, span<F> score_fn);
```

# WAND

```cpp
template<class T>
// requires ScoredPostingList<T>
wand(span<T> postings);

template<class T, class F>
// requires UnscoredPostingList<T> && TermScoreFn<F>
wand(span<T> postings, span<F> score_fn);
```