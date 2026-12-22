# Generics
```typescript
function identity<T>(v: T): T { return v; }
const n = identity<number>(42);
