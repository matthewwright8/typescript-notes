# Decorators
```typescript
function log(target: any, key: string) { ... }
class Service {
  @log
  run() {}
}
