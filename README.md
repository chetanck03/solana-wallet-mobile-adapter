# Solana Mobile Wallet Adapter - React Native Template

A production-ready React Native template for building Solana mobile dApps with **Solana Mobile Wallet Adapter** and **NativeWind (Tailwind CSS)**. Perfect for creating mobile-first blockchain applications on Android.

![Solana](https://img.shields.io/badge/Solana-Mobile-9945FF?style=for-the-badge&logo=solana)
![React Native](https://img.shields.io/badge/React_Native-0.81-61DAFB?style=for-the-badge&logo=react)
![Expo](https://img.shields.io/badge/Expo-~54.0-000020?style=for-the-badge&logo=expo)
![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178C6?style=for-the-badge&logo=typescript)
![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-4.2-38B2AC?style=for-the-badge&logo=tailwind-css)

## Features

- **Solana Mobile Wallet Adapter** - Connect to Phantom, Solflare, and other Solana wallets
- **NativeWind (Tailwind CSS)** - Utility-first styling for React Native
- **Expo SDK 54** - Fast development with Expo tools
- **Android Support** - Optimized for Android devices
- **Wallet Integration** - Connect, disconnect, and check SOL balance
- **React Hooks** - Custom hooks for wallet management
- **TypeScript** - Full type safety
- **Web3.js Integration** - Interact with Solana blockchain

## Prerequisites

Before you begin, ensure you have the following installed:

- **Node.js** (v18 or higher)
- **npm** or **yarn**
- **Android Studio** (for Android development)
- **Java Development Kit (JDK)** 17 or higher
- **Expo CLI**: `npm install -g expo-cli`
- **A Solana wallet app** on your Android device (Phantom, Solflare, etc.)

## Installation

### 1. Clone the Repository

```bash
git clone https://github.com/chetanck03/solana-wallet-mobile-adapter.git
cd solana-wallet-mobile-adapter
```

### 2. Install Dependencies

```bash
npm install
# or
yarn install
```

### 3. Install Expo Dev Client

```bash
npx expo install expo-dev-client
```

## Running the App

### Development Build (Android)

1. **Start the Metro bundler:**
```bash
npm start
```

2. **Build and run on Android:**
```bash
npm run android
```

Or use Expo:
```bash
npx expo run:android
```

### Using Expo Go (Limited Functionality)

Note: Solana Mobile Wallet Adapter requires a development build and won't work with Expo Go.

```bash
npm start
```

## Testing on Device

1. Enable **Developer Mode** on your Android device
2. Enable **USB Debugging**
3. Connect your device via USB
4. Install a Solana wallet (Phantom, Solflare, etc.)
5. Run `npm run android`

## Project Structure

```
solana-mobile-template/
├── src/
│   ├── components/
│   │   └── ConnectButton.tsx    # Wallet connect button component
│   ├── hooks/
│   │   └── useWallet.ts         # Custom wallet hook
│   └── polyfills.ts             # Required polyfills for crypto
├── assets/                       # Images and icons
├── android/                      # Android native code
├── App.tsx                       # Main app component
├── app.json                      # Expo configuration
├── tailwind.config.js            # Tailwind CSS configuration
├── global.css                    # Global styles
└── package.json                  # Dependencies
```

## Configuration

### Tailwind CSS Setup

The project uses **NativeWind v4** for Tailwind CSS support. Configuration is in `tailwind.config.js`:

```javascript
module.exports = {
  content: [
    "./App.{js,jsx,ts,tsx}",
    "./src/**/*.{js,jsx,ts,tsx}"
  ],
  theme: {
    extend: {},
  },
  plugins: [],
}
```

### Solana Network

By default, the app connects to **Solana Devnet**. To change the network, modify the RPC endpoint in `src/hooks/useWallet.ts`:

```typescript
// Devnet
const connection = new Connection(clusterApiUrl('devnet'));

// Mainnet-beta
const connection = new Connection(clusterApiUrl('mainnet-beta'));
```

## Usage Examples

### Connect Wallet

```typescript
import { useWallet } from './src/hooks/useWallet';

function MyComponent() {
  const wallet = useWallet();

  const handleConnect = async () => {
    try {
      await wallet.connect();
      console.log('Connected:', wallet.publicKey?.toBase58());
    } catch (error) {
      console.error('Connection failed:', error);
    }
  };

  return (
    <Button onPress={handleConnect}>
      Connect Wallet
    </Button>
  );
}
```

### Get Balance

```typescript
const balance = await wallet.getBalance();
console.log(`Balance: ${balance} SOL`);
```

### Disconnect Wallet

```typescript
wallet.disconnect();
```

## Key Dependencies

| Package | Version | Purpose |
|---------|---------|---------|
| `@solana-mobile/mobile-wallet-adapter-protocol` | ^2.2.5 | Solana Mobile Wallet Adapter |
| `@solana/web3.js` | ^1.98.4 | Solana Web3 library |
| `nativewind` | ^4.2.2 | Tailwind CSS for React Native |
| `expo` | ~54.0.33 | Expo framework |
| `react-native` | 0.81.5 | React Native framework |
| `typescript` | ~5.9.2 | TypeScript support |

## Styling with NativeWind

Use Tailwind CSS classes directly in your components:

```tsx
<View className="flex-1 bg-purple-900 items-center justify-center">
  <Text className="text-white text-3xl font-bold">
    Hello Solana!
  </Text>
</View>
```

## Security Best Practices

- Never store private keys in the app
- Always use the Mobile Wallet Adapter for signing
- Validate all transactions before signing
- Use secure connections (HTTPS) for RPC endpoints
- Implement proper error handling

## Troubleshooting

### Build Errors

**Issue:** `Unable to resolve module crypto`
```bash
npm install react-native-get-random-values buffer
```

**Issue:** Gradle build fails
```bash
cd android
./gradlew clean
cd ..
npm run android
```

### Wallet Connection Issues

- Ensure you have a Solana wallet app installed
- Check that the wallet app is updated to the latest version
- Verify your device is running Android 7.0 or higher

## Resources

- [Solana Mobile Documentation](https://docs.solanamobile.com/)
- [Solana Web3.js Docs](https://solana-labs.github.io/solana-web3.js/)
- [NativeWind Documentation](https://www.nativewind.dev/)
- [Expo Documentation](https://docs.expo.dev/)
- [React Native Documentation](https://reactnative.dev/)

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- [Solana Mobile Team](https://github.com/solana-mobile) for the Mobile Wallet Adapter
- [NativeWind Team](https://github.com/marklawlor/nativewind) for Tailwind CSS support
- [Expo Team](https://expo.dev/) for the amazing development tools

## Support

If you have any questions or need help, feel free to:

- Open an issue on GitHub
- Join the [Solana Discord](https://discord.gg/solana)
- Check out [Solana Stack Exchange](https://solana.stackexchange.com/)

---

Made with love for the Solana ecosystem

**Happy Building!**
