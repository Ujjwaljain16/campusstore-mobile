# CampusStore

A campus-essentials browsing app built with Expo (SDK 58), React Native and TypeScript. Students can browse stationery, snacks, study gear, bottles and room essentials. It's a browsing interface only; there's no cart or checkout.

## Run it

```bash
npm install
npx expo start
```

Press `a` for the Android emulator, or scan the QR code with Expo Go.

## Milestones

### Assignment 1: static home
- Navy header with the app name, tagline and campus location; the name and an "Open till 11 PM" badge sit in a `flexDirection: 'row'` row
- Uncontrolled search `TextInput` with a placeholder
- `ScrollView` with a "Shop by Category" title and intro text
- All styles in `StyleSheet.create`, every string inside `<Text>`, screen wrapped in `SafeAreaView`

### Assignment 2: interactive search + category grid
- Search box is now controlled: `searchQuery` in `useState`, wired through `value` and `onChangeText`
- A ✕ clear button shows only while the box has text; "Searching for: …" appears when the trimmed text isn't empty (nothing is filtered yet)
- `src/data/categories.ts` exports a `Category` type and 6 campus categories
- `src/components/CategoryCard.tsx` is a reusable, accessible `Pressable` card taking `category` and `onPress(category)`
- Home builds a two-column `flexWrap` grid with `categories.map` (keyed by `id`); tapping a card shows an alert with its name

### Assignment 3: category navigation
- Root `src/app/_layout.tsx` is now a `Stack`; `src/app/(tabs)/_layout.tsx` holds the native Home/Explore tabs
- Home and Explore moved into the `(tabs)` route group
- One dynamic screen, `src/app/category/[id].tsx`, reads `id` with `useLocalSearchParams<{ id: string }>()` and looks it up with `categories.find`
- Tapping a category runs `router.push({ pathname: '/category/[id]', params: { id } })` instead of showing an alert
- The header title is `category?.name ?? 'Category'`; an unknown ID such as `/category/999` shows "Category not found", and Back returns home

### Assignment 4: products + reusable cards
- `src/data/products.ts` exports a `Product` type (`id, categoryId, name, price: number, quantity, image`) and 11 campus products across 5 categories (at least 2 each); every `categoryId` matches a real `Category.id`
- `src/components/ProductCard.tsx` takes `product` and `onAdd: (product: Product) => void` and shows the image, name (2 lines max), pack size, `₹` price and an ADD button
- The category screen keeps only that category's items with `products.filter(p => p.categoryId === id)` and renders them in a two-column ScrollView + map
- ADD shows a product-specific "cart is coming soon" alert; there's no cart state
- The unknown-category screen still works
