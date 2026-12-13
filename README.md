# Bitget Wallet clone

Native Android WebView shell + BEP-20 wallet on BNB Smart Chain.

## v1.1.0
- Live prices: DexScreener + Binance, 20s refresh
- On-chain balances via BSC RPC once a key is imported
- BIP-39 create, private key import/export
- Signed BEP-20 transfers with tx hash, BscScan link, receipt polling
- Live gas estimate with 0.023 BNB floor gate
- Inline SVG token marks, market tab, token detail, swap quote, settings

## Build
./gradlew assembleRelease
