# RTK Query + Auth Token – Quick Obsidian Cheat Sheet  
(Everything you learned in this thread – distilled for long-term memory)

### 1. Where the token is automatically added  
**File:** `src/services/baseQuery.ts`  
```ts
export const baseQueryWithAuth = fetchBaseQuery({
  baseUrl: import.meta.env.VITE_API_BASE_URL,
  prepareHeaders: (headers, { getState }) => {
    const token = (getState() as RootState).auth.token; // ← your token location
    if (token) headers.set('Authorization', `Bearer ${token}`);
    return headers;
  },
});
```
→ This function runs BEFORE **every single** RTK Query request (query, mutation, refetch, etc.)

### 2. How to plug it into your API  
```ts
export const api = createApi({
  baseQuery: baseQueryWithAuth,   // ← ONE LINE = token forever
  endpoints: (build) => ({ … }),
});
```
→ After this, you never manually add headers again.

### 3. Your real API response shape was weird  
Backend returns:
```json
{ "data": { "ViewList": [...], "Page": 0, "LastPage": 2, ... }, "IsSucces": true }
```
But RTK Query + UI expect:
```ts
{ data: T[], meta: { page, totalPages, ... } }
```
Fix → **custom transformResponse** inside `createPaginatedQuery`

### 4. Final working transformResponse (copy-paste)
```ts
transformResponse: (res: any): PaginatedResponse<AwardItem> => {
  const d = res.data || {};
  return {
    data: d.ViewList || [],
    meta: {
      page: (d.Page ?? 0) + 1,           // convert to 1-based for UI
      pageSize: d.PageSize ?? 10,
      totalPages: (d.LastPage ?? 0) + 1,
      total: ((d.LastPage ?? 0) + 1) * (d.PageSize ?? 10),
    },
  };
}
```

### 5. Delete mutation that actually works
```ts
deleteAward: createMutation<any, number>(build, {
  url: (id) => `/resume/award/${id}`,
  method: 'DELETE',
  tags: ['Award'],
}),
```
+ `invalidatesTags: ['Award']` → list auto-refetches after delete

### 6. In component – clean & type-safe
```ts
const { data: awards = [], meta } = useFetchAwardsQuery({ page: 0 });
const [deleteAward, { isLoading: isDeleting }] = useDeleteAwardMutation();

<AppButton onPress={() => handleDelete(id)} />
```

### 7. Pagination (real working version)
```ts
const [page, setPage] = useState(0);
useFetchAwardsQuery({ page, pageSize: 10 });

<AppPagination
  meta={{ page: page + 1, totalPages: meta?.totalPages ?? 1 }}
  onPageChange={(p) => setPage(p - 1)}   // UI 1-based → backend 0-based
/>
```

### 8. Summary – The Magic Triangle
```
Token → baseQuery.prepareHeaders
Weird API → transformResponse
Cache invalidation → invalidatesTags
```
Fix these three things → RTK Query becomes pure joy.

Save this note in Obsidian – you’ll thank yourself every time you create a new API slice!