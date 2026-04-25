# Patch server/src/index.js

Add these imports near the top:

```js
import { ensureAdvancedSchema } from './advancedSchema.js';
import advancedRoutes from './advancedRoutes.js';
```

Inside your `start()` function, after `await ensureSchema();`, add:

```js
await ensureAdvancedSchema();
```

Before `app.listen(...)`, add:

```js
app.use('/advanced', advancedRoutes);
```
