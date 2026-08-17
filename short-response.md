# Short Response: useEffect, Fetching, and the Vite Proxy

Answer each question below. Write in complete sentences (3–5 per answer).

---

## Question 1 — useEffect and the Dependency Array

Explain what `useEffect` does and the role of the dependency array. In your answer, describe the difference in behavior between these three calls:

```js
useEffect(sideEffect);
useEffect(sideEffect, []);
useEffect(sideEffect, [currentUser]);
```

**Your answer:**
`useEffect` runs side effects, such as fetching data or touching the DOM, after a render. The dependency array controls when it re-runs, only firing again when something in it changes. `useEffect(sideEffect)` has no array, so it runs after every render. `useEffect(sideEffect, [])` has an empty array, so it only runs once, after the first render. `useEffect(sideEffect, [currentUser])` runs once at first, then again only when `currentUser` changes.
---

## Question 2 — Why Not `async` Directly?

The code below throws an error. Explain why and what the correct workaround is?

```jsx
// This throws an error — why?
const loadData = async () => {
  const { data } = await loadData();
  setData(data);
};

useEffect(loadData, []);
```

**Your answer:**
The code throws an error because `loadData` calls itself inside its own body, `await loadData()`. It keeps calling itself over and over never stopping instead of fetching the real data. The fix is to define the fetch logic as a different function, so `loadData` calls it instead of calling itself. Also, `useEffect` expects the callback to return nothing, but this code returns a Promise. The fix is to define the async function separately and invoke it inside the effect, like `useEffect(() => { getData(); }, []`)`.
---

## Question 3 — Refetch After Write

Describe the **refetch-after-write** pattern. Why do we re-fetch the full list from the server after a POST, PATCH, or DELETE, rather than just updating the state array directly in the frontend?

**Your answer:**
The **refetch-after-write** pattern means that after sending a `POST`, `PATCH`, or `DELETE` request, the frontend fetches the updated list of data from the server. The server may modify the data by adding IDs, timestamps, default values, or applying other changes. The refetching makes sure that the frontend has the most accurate and up-to-date data. Updating the state directly can cause the frontend and server to become inconsistent and requires additional logic to keep them in sync.
---

## Question 4 — Same-Origin vs. Cross-Origin and the Vite Proxy

In development, the React app runs on `http://localhost:5173` and the Express server runs on `http://localhost:8080`.

(a) If you write `fetch('/api/entries')` in your React code, what origin does the request go to (without a proxy)?

(b) What does the Vite proxy do, and how does it solve that problem?

(c) Why don't we need the proxy in production?

**Your answer:**
(a) The request goes to the same origin as the React app `http://localhost:5173`.
(b) The Vite proxy takes requests that start with `/api` and sends them to the Express server at `http://localhost:8080`. This allows the React app to use `/api/entries` without having to specify the different port.
(c) We don't need the proxy in production because the frontend and backend are hosted together. The proxy is needed during development because the React and Express servers are running on different ports.
---

## Question 5 — Bug Fix

The component below is supposed to fetch a list of posts when the user types a search query and hits Search. But it has a bug: every time any state in `App` updates (for any reason), the fetch fires again — even when the search query hasn't changed.

Identify the bug and explain why the original code causes this behavior. Then explain how you would fix it.

```jsx
const App = () => {
  const [query, setQuery] = useState('');
  const [posts, setPosts] = useState([]);
  const [count, setCount] = useState(0);

  // Bug is here
  useEffect(() => {
    const load = async () => {
      if (!query) return;
      const { data } = await searchPosts(query);
      setPosts(data);
    };
    load();
  });

  return (
    <>
      <button onClick={() => setCount(c => c + 1)}>Clicked {count} times</button>
      <input value={query} onChange={e => setQuery(e.target.value)} />
      <button onClick={() => {}}>Search</button>
      <PostList posts={posts} />
    </>
  );
};
```

**Your answer:**
The bug is in the `useEffect` because it is missing a dependency array. The original code causes this behavior because the `useEffect` runs after every render. To fix this, we can add query to the dependency array so the effect only runs when query changes.

```jsx
useEffect(() => {
  const load = async () => {
    if (!query) return;
    const { data } = await searchPosts(query);
    setPosts(data);
  };
  load();
}, [query]);
```
---
