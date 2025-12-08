# 🚀 Next Steps After FHEVM v0.9 Migration

## ✅ Đã Hoàn Thành

1. ✅ Đã cập nhật tất cả dependencies lên FHEVM v0.9
2. ✅ Đã cập nhật Solidity contracts (SepoliaConfig → ZamaEthereumConfig)
3. ✅ Đã cập nhật Relayer SDK configuration
4. ✅ Đã compile contracts thành công
5. ✅ Đã tạo file `.env` từ template

## 📝 Các Bước Cần Thực Hiện Tiếp Theo

### Bước 1: Cấu Hình Environment Variables

Mở file `.env` và điền các thông tin sau:

```bash
# Mnemonic của ví Metamask (12 từ)
MNEMONIC="your twelve word mnemonic here"

# Infura API Key (lấy từ https://infura.io)
INFURA_API_KEY="your_infura_project_id"

# RPC URL cho Sepolia (hoặc dùng Infura)
SEPOLIA_RPC_URL="https://sepolia.infura.io/v3/your_infura_project_id"

# Etherscan API Key (để verify contracts - lấy từ https://etherscan.io)
ETHERSCAN_API_KEY="your_etherscan_api_key"
```

**Lưu ý quan trọng:**
- Đảm bảo ví của bạn có đủ Sepolia ETH (test ETH) để deploy
- Có thể lấy Sepolia ETH miễn phí từ các faucets:
  - https://sepoliafaucet.com/
  - https://www.alchemy.com/faucets/ethereum-sepolia
  - https://cloud.google.com/application/web3/faucet/ethereum/sepolia

### Bước 2: Deploy Contracts Lên Sepolia

Sau khi đã cấu hình `.env`, chạy lệnh deploy:

```bash
npm run deploy:sepolia
```

Lệnh này sẽ deploy 2 contracts:
- `FHECounter` - Contract demo counter với FHE
- `FlipCardStore` - Contract chính cho card pack game

**Kết quả sẽ hiển thị:**
```
FHECounter contract: 0x...
FlipCardStore contract: 0x...
```

**⚠️ LƯU Ý: GHI LẠI ĐỊA CHỈ CONTRACTS ĐÃ DEPLOY!**

### Bước 3: Cập Nhật Contract Address Trong Frontend

Sau khi deploy thành công, cập nhật địa chỉ contract mới trong frontend:

**File cần update:** `card-pack-frontend/lib/contracts/config.ts`

```typescript
// Thay thế địa chỉ cũ bằng địa chỉ FlipCardStore mới
export const CARD_PACK_CONTRACT_ADDRESS = "0xĐỊA_CHỈ_MỚI_CỦA_FLIPCARDSTORE" as `0x${string}`
```

### Bước 4: Verify Contracts (Tùy Chọn Nhưng Khuyến Nghị)

Verify contracts trên Etherscan để người dùng có thể đọc code:

```bash
# Thay <ADDRESS> bằng địa chỉ FlipCardStore vừa deploy
npm run verify:sepolia -- <ADDRESS>
```

### Bước 5: Cài Đặt Dependencies Cho Frontend

```bash
cd card-pack-frontend
npm install
```

### Bước 6: Cấu Hình Environment Variables Cho Frontend

Tạo file `.env.local` trong folder `card-pack-frontend`:

```bash
cd card-pack-frontend
# Copy file .env.example nếu có, hoặc tạo mới
```

Nội dung file `.env.local`:

```env
# Relayer API Key (nếu sử dụng Zama Relayer cho gasless transactions)
NEXT_PUBLIC_ZAMA_RELAYER_API_KEY=your_relayer_api_key_here
ZAMA_RELAYER_API_KEY=your_server_relayer_key_here

# Chain ID (Sepolia = 11155111)
NEXT_PUBLIC_CHAIN_ID=11155111
```

**Lưu ý:** Nếu không có Relayer API key, app vẫn hoạt động bình thường nhưng không có gasless transactions.

### Bước 7: Chạy Frontend

```bash
cd card-pack-frontend
npm run dev
```

Ứng dụng sẽ chạy tại: http://localhost:3000

### Bước 8: Test Ứng Dụng

1. **Kết nối ví:** 
   - Mở app ở http://localhost:3000
   - Click "Connect Wallet" 
   - Chọn Metamask và kết nối
   - Đảm bảo ví đang ở Sepolia network

2. **Test mua pack:**
   - Chọn một pack type (Pokemon Small, One Piece Medium, hoặc One Piece Large)
   - Click "Buy & Open"
   - Xác nhận transaction trong Metamask
   - Xem card được mở ra

3. **Test sell card:**
   - Sau khi mở pack, click "Sell Card"
   - Xác nhận transaction
   - Balance của bạn sẽ tăng

4. **Test withdraw:**
   - Vào profile page
   - Click "Withdraw"
   - Nhận ETH về ví

## 🔍 Kiểm Tra & Debug

### Nếu Deploy Thất Bại:

1. **Kiểm tra .env file:**
   - Đảm bảo MNEMONIC đúng format (12 từ cách nhau bởi khoảng trắng)
   - Đảm bảo INFURA_API_KEY đúng
   - Kiểm tra ví có đủ Sepolia ETH

2. **Kiểm tra network:**
   ```bash
   # Test connection tới Sepolia
   npx hardhat accounts --network sepolia
   ```

3. **Xem log chi tiết:**
   ```bash
   npm run deploy:sepolia -- --show-stack-traces
   ```

### Nếu Frontend Không Kết Nối Được:

1. **Kiểm tra contract address:**
   - Đảm bảo đã update đúng địa chỉ trong `config.ts`
   - Địa chỉ phải bắt đầu bằng `0x`

2. **Kiểm tra network:**
   - Metamask phải ở Sepolia network
   - Chain ID phải là 11155111

3. **Kiểm tra console log:**
   - Mở Developer Tools (F12)
   - Xem Console tab để debug errors

## 📋 Checklist Hoàn Chỉnh

- [ ] Đã điền đầy đủ thông tin vào `.env`
- [ ] Ví deployer có đủ Sepolia ETH
- [ ] Đã chạy `npm run deploy:sepolia` thành công
- [ ] Đã ghi lại địa chỉ FlipCardStore contract
- [ ] Đã cập nhật địa chỉ contract trong `card-pack-frontend/lib/contracts/config.ts`
- [ ] Đã verify contracts trên Etherscan (optional)
- [ ] Đã cài dependencies cho frontend: `cd card-pack-frontend && npm install`
- [ ] Đã tạo `.env.local` trong card-pack-frontend (nếu cần)
- [ ] Đã chạy `npm run dev` trong card-pack-frontend
- [ ] Đã test connect wallet
- [ ] Đã test buy & open pack
- [ ] Đã test sell card
- [ ] Đã test withdraw

## 🎯 Tài Nguyên Hữu Ích

### FHEVM Documentation
- [FHEVM v0.9 Migration Guide](https://docs.zama.org/protocol/solidity-guides/development-guide/migration)
- [FHEVM Development Guide](https://docs.zama.org/protocol/solidity-guides/development-guide)
- [Public Decryption Examples](https://github.com/zama-ai/fhevm-contracts/tree/main/examples)

### Sepolia Testnet Resources
- [Sepolia Faucet (Alchemy)](https://www.alchemy.com/faucets/ethereum-sepolia)
- [Sepolia Faucet (Google Cloud)](https://cloud.google.com/application/web3/faucet/ethereum/sepolia)
- [Sepolia Etherscan](https://sepolia.etherscan.io/)

### Web3 Tools
- [Infura Dashboard](https://infura.io/dashboard)
- [Etherscan API Keys](https://etherscan.io/myapikey)
- [Metamask](https://metamask.io/)

## ❓ Câu Hỏi Thường Gặp

### Q: Tôi không có Sepolia ETH, lấy ở đâu?
A: Sử dụng các faucets miễn phí:
- https://sepoliafaucet.com/
- https://www.alchemy.com/faucets/ethereum-sepolia

### Q: Deploy mất bao nhiêu ETH?
A: Thường mất khoảng 0.01-0.05 Sepolia ETH cho cả 2 contracts

### Q: Tôi có thể deploy lên mainnet không?
A: Có, nhưng:
- FHEVM v0.9 hiện chỉ support Sepolia testnet
- Cần đợi Zama chính thức support mainnet
- Cần audit kỹ security trước khi deploy mainnet

### Q: Contract cũ của tôi còn hoạt động không?
A: KHÔNG. Contracts được deploy bằng FHEVM v0.8 sẽ không tương thích với SDK v0.9. Bạn phải deploy lại.

### Q: Tôi cần Relayer API key không?
A: KHÔNG bắt buộc. Relayer chỉ cần nếu bạn muốn:
- Gasless transactions cho users
- Public decryption workflow (nếu dùng encrypted data)

## 🎉 Kết Luận

Migration đã hoàn tất! Hãy làm theo các bước trên để deploy và test ứng dụng của bạn.

Nếu gặp vấn đề, hãy:
1. Kiểm tra logs kỹ càng
2. Xem lại checklist
3. Tham khảo documentation của Zama
4. Kiểm tra GitHub issues của FHEVM

Good luck! 🚀
