# Title `ReFiSwapRebateHook::ChangeFee` does not emit event after protocol state is changed 
Impact: L
Likelihood: H  

# Root + Impact

## Description

* Describe the normal behavior in one or more sentences

* Explain the specific issue or problem in one or more sentences

```solidity
function ChangeFee(bool _isBuyFee, uint24 _buyFee, bool _isSellFee, uint24 _sellFee) external onlyOwner {
@>        if (_isBuyFee) buyFee = _buyFee;
@>        if (_isSellFee) sellFee = _sellFee;
    }
```

## Risk

**Likelihood**:

* Reason 1 // Describe WHEN this will occur (avoid using "if" statements)

* Reason 2

**Impact**:

* Impact 1

* Impact 2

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
