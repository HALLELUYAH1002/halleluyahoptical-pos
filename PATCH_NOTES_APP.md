# Patch client/src/App.jsx

Import the advanced module:

```js
import AdvancedModules from './AdvancedModules.jsx';
```

Add `advanced` into your tabs array:

```js
const tabs = ['dashboard', 'inventory', 'customers', 'patients', 'sales', 'debtors', 'staff', 'branches', 'history', 'advanced'];
```

Then inside your main return area, add:

```jsx
{tab === 'advanced' && (
  <AdvancedModules api={api} user={user} branches={branches} />
)}
```
