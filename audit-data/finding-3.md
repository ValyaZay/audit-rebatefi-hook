# Title `ReFiSwapRebateHook::ChangeFee` does not emit event after protocol state is changed 
Impact: L
Likelihood: H  

# Root + Impact

## Description

* An event should be emitted once a state of the protocol is changed, but no events were emitted.

```solidity
function ChangeFee(bool _isBuyFee, uint24 _buyFee, bool _isSellFee, uint24 _sellFee) external onlyOwner {
@>        if (_isBuyFee) buyFee = _buyFee;
@>        if (_isSellFee) sellFee = _sellFee;
    }
```

## Risk

**Likelihood**:

* The issue occurs every time an owner changes fee.

**Impact**:

* No data is provided by the protocol to any concerned third-party, reducing on-chain observability and making it harder for off-chain indexers, UIs, and auditors to track history.

## Proof of Concept

```solidity
function ChangeFee(bool _isBuyFee, uint24 _buyFee, bool _isSellFee, uint24 _sellFee) external onlyOwner {
@>        if (_isBuyFee) buyFee = _buyFee;
@>        if (_isSellFee) sellFee = _sellFee;
    }

```

## Recommended Mitigation

```diff
+event BuyFeeChanged(uint24 buyFee);
+event SellFeeChanged(uint24 sellFee);
function ChangeFee(bool _isBuyFee, uint24 _buyFee, bool _isSellFee, uint24 _sellFee) external onlyOwner {
-        if (_isBuyFee) buyFee = _buyFee;
+        if (_isBuyFee) {
+            buyFee = _buyFee;
+            emit BuyFeeChanged(buyFee);
+        }
-        if (_isSellFee) sellFee = _sellFee;
+        if (_isSellFee) {
+            sellFee = _sellFee;
+            emit SellFeeChanged(sellFee);
+        }
}
```
