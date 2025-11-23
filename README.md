# Filecoin Uploader

A minimal, standalone Filecoin storage dApp built with Next.js and SynapseSDK for uploading files directly to the Filecoin network.

## Features

- 🚀 **Simple File Upload**: Drag & drop or click to select files
- 📊 **Real-time Progress**: Track upload progress with status updates
- 🌐 **Filecoin Integration**: Upload directly to Filecoin Calibration testnet
- 💳 **Wallet Support**: Connect with MetaMask, Rainbow, and other popular wallets
- 🔗 **Verification**: Get Piece CID and Deal ID for uploaded files
- 📱 **Responsive Design**: Works on desktop and mobile devices

## Tech Stack

- **Frontend**: Next.js 14, React 18, TypeScript
- **Blockchain**: Wagmi v2, Viem, RainbowKit
- **Storage**: SynapseSDK for Filecoin integration
- **Styling**: Tailwind CSS
- **State Management**: TanStack Query

## Project Structure

```
filecoin-uploader/
├── frontend/                    # Next.js app
│   ├── src/
│   │   ├── components/         # React components
│   │   │   └── FileUploader.tsx
│   │   ├── hooks/              # Custom hooks
│   │   │   ├── useFilecoinUpload.ts
│   │   │   └── useEthers.ts
│   │   ├── utils/              # Utility functions
│   │   │   └── wagmi.ts
│   │   └── app/                # Next.js app router
│   │       ├── page.tsx
│   │       ├── layout.tsx
│   │       └── globals.css
│   ├── package.json
│   ├── tailwind.config.js
│   └── tsconfig.json
├── package.json                # Root workspace
└── README.md
```

## Quick Start

### 1. Clone and Setup

```bash
# Clone the repository
git clone <repository-url>
cd filecoin-uploader

# Install dependencies
npm install

# Navigate to frontend
cd frontend
npm install
```

### 2. Get Test FIL

Visit the Filecoin Calibration faucet to get test FIL:

- [Calibration Faucet](https://faucet.calibration.fildepot.org/)
- Connect your wallet and request test FIL

### 3. Start Development Server

```bash
npm run dev
```

Visit [http://localhost:3000](http://localhost:3000) to see the app.

## Usage

1. **Connect Wallet**: Click "Connect Wallet" in the top-right corner
   - Supports MetaMask, Rainbow, and other EVM wallets
   - Make sure you're on the Filecoin Calibration testnet

2. **Upload File**:
   - Click "Select File or Drag & Drop"
   - Choose any file from your device
   - The upload starts automatically

3. **Track Progress**:
   - See real-time upload progress
   - Monitor status updates throughout the process

4. **Get Results**:
   - Receive Piece CID for file identification
   - Get Deal ID for storage verification
   - Transaction hash for blockchain confirmation

## Configuration

### Environment Variables

Create `.env.local` in the frontend directory:

```env
NEXT_PUBLIC_WALLET_CONNECT_PROJECT_ID=your_walletconnect_project_id
```

### Network Configuration

The app is configured for Filecoin Calibration testnet by default. You can modify the wagmi configuration in `src/utils/wagmi.ts`:

```typescript
// Add mainnet if needed
import { filecoinCalibration, filecoin } from 'wagmi/chains'

export const config = createConfig({
  chains: [filecoinCalibration, filecoin],
  // ... rest of config
})
```

## API Reference

### useFilecoinUpload Hook

```typescript
import { useFilecoinUpload } from '../hooks/useFilecoinUpload'

const {
  uploadFile,    // Function to upload files
  resetUpload,   // Reset upload state
  isUploading,   // Upload in progress
  progress,      // Upload progress (0-100)
  status,        // Current status message
  uploadedInfo,  // Upload results
  error          // Error message
} = useFilecoinUpload()
```

### Upload Parameters

```typescript
await uploadFile(file, datasetId?, withCDN?)
```

- `file`: File object to upload
- `datasetId` (optional): Dataset ID for organized storage
- `withCDN` (optional): Enable CDN for faster access

## Build and Deploy

### Build for Production

```bash
npm run build
```

### Deployment

The app can be deployed to any static hosting service:

- **Vercel**: Connect your GitHub repository
- **Netlify**: Drag and drop the build folder
- **IPFS**: Upload to decentralized storage

## Filecoin Integration

The app uses SynapseSDK for Filecoin integration:

1. **File Processing**: Converts files to bytes for network transmission
2. **Deal Creation**: Creates storage deals with Filecoin providers
3. **Payment Handling**: Automatic FIL payment for storage
4. **Verification**: Confirms successful storage on the network

## Common Issues

### "Insufficient balance"
- Make sure you have test FIL in your wallet
- Visit the calibration faucet for test tokens

### "Wallet not connected"
- Refresh the page and reconnect your wallet
- Make sure you're on the correct network (Filecoin Calibration)

### "Upload failed"
- Check your internet connection
- Ensure file size is reasonable (< 1GB recommended)
- Try refreshing the page and uploading again

## Development

### Adding New Features

The project structure is designed for easy extension:

- Add new components to `src/components/`
- Create custom hooks in `src/hooks/`
- Configure wagmi in `src/utils/wagmi.ts`

### Testing

```bash
# Run tests (when added)
npm test

# Lint code
npm run lint
```

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## License

This project is licensed under the MIT License.

## Support

- **GitHub Issues**: Report bugs and request features
- **SynapseSDK Documentation**: [https://github.com/FilOzone/synapse-sdk](https://github.com/FilOzone/synapse-sdk)
- **Filecoin Documentation**: [https://docs.filecoin.io/](https://docs.filecoin.io/)

## Related Projects

- [FS Upload dApp](https://github.com/FIL-Builders/fs-upload-dapp) - Full-featured Filecoin storage app
- [SynapseSDK](https://github.com/FilOzone/synapse-sdk) - Filecoin integration SDK
- [Filecoin](https://filecoin.io/) - Decentralized storage network# filecointest
