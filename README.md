# Spin the Wheel — React Native

A customizable "Spin & Win" wheel component for React Native / Expo apps, built for e-commerce style discount/reward promotions.

## Features

- Animated spin wheel built with `react-native-svg` and `react-native-reanimated`
- Weighted random prize draw — configure odds per prize, weights don't need to sum to 100
- Ready-made prize types: percentage discount, fixed discount, free shipping, voucher, and "no win"
- Result popup with coupon code and description
- Configurable theme (colors, rim, pointer, hub, CTA button)
- Drop-in `SpinWheelModal` for wiring into any screen with `onRedeem` / `onClose` callbacks

## Project structure

```
src/
  components/SpinWheel/
    SpinWheel.tsx        Wheel rendering and spin animation
    SpinWheelModal.tsx   Modal wrapper (visible, onClose, onRedeem, initialSpins)
    CenterHub.tsx         Center hub UI
    Pointer.tsx           Wheel pointer
    ResultPopup.tsx        Prize result popup
    useSpinWheel.ts        Spin state/animation hook
    prizes.ts               Default prize table and weighted draw logic
    theme.ts                Default theme
    types.ts                 Prize, theme, and handle types
  screens/
    SpinWheelExampleScreen.tsx   Example usage
```

## Getting started

```bash
npm install
npm start        # expo start
npm run android   # or: npm run ios / npm run web
```

## Usage

```tsx
import { useState } from 'react';
import { Prize, SpinWheelModal } from './src/components/SpinWheel';

function Example() {
  const [visible, setVisible] = useState(false);

  const handleRedeem = (prize: Prize) => {
    // Apply prize.couponCode to the user's cart/account
  };

  return (
    <SpinWheelModal
      visible={visible}
      onClose={() => setVisible(false)}
      onRedeem={handleRedeem}
      initialSpins={1}
    />
  );
}
```

Customize the prize table by passing your own `Prize[]` (see `src/components/SpinWheel/types.ts` for the shape) instead of the bundled `defaultPrizes`.

## Tech stack

- [Expo](https://expo.dev) (SDK 54)
- React Native 0.81
- React 19
- react-native-svg
- react-native-reanimated
- TypeScript

## Scripts

| Command | Description |
| --- | --- |
| `npm start` | Start the Expo dev server |
| `npm run android` | Start on Android |
| `npm run ios` | Start on iOS |
| `npm run web` | Start on web |
| `npm run typecheck` | Run TypeScript type checking |
