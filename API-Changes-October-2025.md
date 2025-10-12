# API Changes - October 2025

## Overview

This document describes important API changes made in October 2025, including blockchain indexing enhancements, encoding fixes, and timeout adjustments.

---

## Blockchain Indexing (October 10, 2025)

### Feature: Automatic Block Number Capture

**Status**: ✅ Live in Production

All WhiteFlag signals now automatically include blockchain metadata when sent to the Fennel network. This eliminates the need for manual blockchain scanning or transaction lookups.

### New Response Fields

The following endpoints now return additional blockchain metadata:

#### Affected Endpoints:
- `POST /v1/fennel/send_new_signal/`
- `POST /v1/whiteflag/send_signal_with_annotations/`
- `POST /v1/whiteflag/encode_and_send/`
- `GET /v1/fennel/get_signal_by_id/<id>/`
- `GET /v1/fennel/get_signals/`

#### New Fields:
| Field | Type | Description |
|-------|------|-------------|
| `blockNumber` | integer | Block number where the transaction was included |
| `blockHash` | string | Hash of the block containing the transaction |
| `extrinsicIndex` | integer | Position of the transaction within the block (0-based) |
| `executionSuccess` | boolean | Whether the blockchain transaction executed successfully |
| `finalized` | boolean | Whether the block has been finalized (irreversible) |

### Example Response (After October 10, 2025):

```json
{
  "hash": "0x770e2054ba5b19f7d1143932fe32bccef645a905db8e324411322de0ff8de69f",
  "balance": "999500000000000",
  "signal_id": 75,
  "synced": true,
  "blockNumber": 258844,
  "blockHash": "0x1234567890abcdef...",
  "extrinsicIndex": 1,
  "executionSuccess": true
}
```

### Benefits:
- ✅ **No Additional Queries**: Block numbers available immediately in API responses
- ✅ **Blockchain Verification**: Direct transaction verification without blockchain scanning
- ✅ **Frontend Integration**: Easy display of block numbers in UIs
- ✅ **Audit Trail**: Complete transaction history with block references

### Backward Compatibility:
- ✅ **Fully Backward Compatible**: Existing clients will continue to work
- ⚠️ **Signals Before Oct 10, 2025**: Will have `null` values for blockchain fields
- ✅ **New Clients**: Can optionally use the new blockchain metadata fields

---

## WhiteFlag Binary Encoding Fix (October 12, 2025)

### Issue: ASCII Encoding Problem

**Status**: ✅ Fixed in Production

Prior to October 12, 2025, WhiteFlag messages were inadvertently stored as ASCII hex strings instead of binary data. This caused:
- ❌ 200% storage overhead (each byte required 2 bytes)
- ❌ Partner systems unable to decode messages
- ❌ Incompatibility with standard WhiteFlag implementations

### Fix: Binary Hex Storage

**Deployed**: October 12, 2025 15:20 UTC

WhiteFlag messages are now correctly stored in binary hex format with `0x` prefix, which Polkadot.js automatically converts to binary bytes.

### Impact:

**Before Fix** (ASCII Storage):
```javascript
// Stored as ASCII string: "5746313024a0..."
// Each byte required 2 bytes of storage
// Partner systems: "cannot decode your messages"
```

**After Fix** (Binary Storage):
```javascript
// Stored as binary: 0x5746313024a0...
// Each byte requires 1 byte of storage
// Partner systems: "Your test messages are coming through!"
```

### Storage Reduction:
- ✅ **50% smaller** messages on blockchain
- ✅ **Lower transaction fees**
- ✅ **Faster blockchain queries**

### Verification:
- ✅ All messages decode with correct "WF" prefix (bytes 0x57 0x46)
- ✅ Partner confirmation: Messages pass `formatValid: true`
- ✅ Full WhiteFlag protocol compliance

### Affected Messages:
- ✅ **Before Oct 12, 2025**: May have decoding issues with partner systems
- ✅ **After Oct 12, 2025**: Full interoperability guaranteed

---

## API Timeout Increase (October 12, 2025)

### Issue: False Error Responses

**Status**: ✅ Fixed in Production

The API was returning `400 Bad Request` errors for transactions that actually succeeded on the blockchain, because the 15-second timeout was shorter than the actual blockchain finalization time (20-25 seconds).

### Fix: Increased Timeout

**Deployed**: October 12, 2025 15:50 UTC

API timeout increased from **15 seconds** to **30 seconds** to accommodate blockchain finalization.

### Affected Endpoints:
- `POST /v1/whiteflag/send_signal_with_annotations/`

### Impact:

**Before Fix**:
```
Request timeout: 15 seconds
Actual blockchain time: 20-25 seconds
Result: ❌ 400 error (but transaction succeeds)
User Experience: Confusing false errors
```

**After Fix**:
```
Request timeout: 30 seconds  
Actual blockchain time: 20-25 seconds
Result: ✅ Success response
User Experience: Accurate feedback
```

### Benefits:
- ✅ **Accurate Error Reporting**: 400 errors only for actual failures
- ✅ **Improved UX**: Users see success when transactions succeed
- ✅ **Reliable Integration**: Frontends can trust the response status

---

## Migration Guide

### For Existing Integrations

#### 1. Blockchain Indexing (Optional Enhancement)

If you want to use the new blockchain metadata:

```javascript
// Before (still works)
const response = await fetch('/api/v1/fennel/send_new_signal/', {
  method: 'POST',
  body: JSON.stringify({ signal: 'test' }),
  headers: { 'Authorization': 'Token YOUR_TOKEN' }
});
const { hash, signal_id, synced } = await response.json();

// After (with blockchain metadata)
const response = await fetch('/api/v1/fennel/send_new_signal/', {
  method: 'POST',
  body: JSON.stringify({ signal: 'test' }),
  headers: { 'Authorization': 'Token YOUR_TOKEN' }
});
const { 
  hash, 
  signal_id, 
  synced,
  blockNumber,      // NEW
  blockHash,        // NEW
  extrinsicIndex,   // NEW
  executionSuccess  // NEW
} = await response.json();

// Display block number to users
console.log(`Transaction in block ${blockNumber}`);
```

#### 2. Timeout Handling

If you have client-side timeouts, ensure they're at least 35 seconds:

```javascript
// Update client timeout
const controller = new AbortController();
const timeout = setTimeout(() => controller.abort(), 35000); // 35 seconds

try {
  const response = await fetch('/api/v1/whiteflag/send_signal_with_annotations/', {
    method: 'POST',
    signal: controller.signal,
    // ...
  });
} catch (error) {
  if (error.name === 'AbortError') {
    console.error('Request timed out after 35 seconds');
  }
} finally {
  clearTimeout(timeout);
}
```

#### 3. Message Encoding

No changes required for clients - the encoding fix is transparent. However, if you're decoding messages externally:

```python
# Messages are now binary hex (0x5746...)
import binascii

def decode_whiteflag_message(hex_string):
    # Remove 0x prefix if present
    hex_clean = hex_string.replace('0x', '')
    
    # Convert hex to bytes
    message_bytes = binascii.unhexlify(hex_clean)
    
    # First two bytes should be "WF" (0x57 0x46)
    prefix = message_bytes[0:2].decode('ascii')
    assert prefix == 'WF', f"Invalid WhiteFlag prefix: {prefix}"
    
    return message_bytes
```

---

## Testing Recommendations

### 1. Verify Blockchain Metadata

```bash
# Send a test signal
curl -X POST https://app.fennel.network/api/v1/fennel/send_new_signal/ \
  -H "Authorization: Token YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"signal": "test"}' | jq '.'

# Expected response includes:
# - blockNumber (integer)
# - blockHash (string starting with 0x)
# - extrinsicIndex (integer >= 0)
# - executionSuccess (true for successful transactions)
```

### 2. Verify Timeout Handling

```bash
# Send signal with annotation (takes 20-25 seconds)
time curl -X POST https://app.fennel.network/api/v1/whiteflag/send_signal_with_annotations/ \
  -H "Authorization: Token YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "signal_body": {...},
    "annotation_text": "Test annotation",
    "annotation_mime_type": "text/plain"
  }'

# Should return 200 OK after 20-25 seconds (not 400 error)
```

### 3. Verify Message Encoding

```bash
# Fetch a recent signal
curl https://app.fennel.network/api/v1/fennel/get_signal_by_id/75/ \
  -H "Authorization: Token YOUR_TOKEN" | jq '.signal_text'

# Output should be hex string like:
# "5746313024a0000000..." (starts with 5746 = "WF" in hex)
```

---

## Support & Documentation

### Additional Resources

- **Blockchain Indexing Guide**: `/DOCUMENTATION/Indexing/howtoeasilyuseindexer.md`
- **Query Block Numbers**: `/DOCUMENTATION/Indexing/QUERY_BLOCK_NUMBER_GUIDE.md`
- **Encoding Fix Details**: `/DOCUMENTATION/oct42025updates/ENCODINGISSUE/PARTNER-CONFIRMATION-SUCCESS.md`
- **Complete Verification**: `/DOCUMENTATION/oct42025updates/ENCODINGISSUE/COMPLETE-VERIFICATION-SUCCESS.md`

### Django Management Commands

New utility commands for querying blockchain data:

```bash
# Find signals by block number
python manage.py find_signal_blocks --start-block 258000 --end-block 259000

# Find signals by date
python manage.py find_signal_blocks --start-date 2025-10-12 --end-date 2025-10-13

# Export to CSV
python manage.py find_signal_blocks --start-date 2025-10-12 --csv signals.csv

# Query specific signal
python manage.py find_signal_blocks --id 75 --json
```

### Contact

For questions or issues related to these changes:
- Create an issue on GitHub
- Contact the Fennel Labs team
- Check the partner verification results in `/DOCUMENTATION/oct42025updates/ENCODINGISSUE/`

---

## Changelog Summary

| Date | Change | Impact | Status |
|------|--------|--------|--------|
| Oct 10, 2025 | Blockchain indexing fields added | Enhancement | ✅ Live |
| Oct 12, 2025 | Binary encoding fix | Critical fix | ✅ Live |
| Oct 12, 2025 | Timeout increase (15s → 30s) | Bug fix | ✅ Live |

---

**Last Updated**: October 12, 2025  
**API Version**: v1.0.1  
**Status**: All changes deployed and verified in production
