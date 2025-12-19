# WhatsApp Notification Fix Guide

## Problem

Personalized notifications are being sent (local notification works), but WhatsApp messages are not being received.

## Root Cause

The phone number is not being passed from the Flutter app to the backend API when sending personalized notifications.

## Solution Applied

### Fix in Flutter App

**File:** `mensa/lib/screens/menstruation/menstruation_home.dart`

**Change:** Added phone number retrieval before sending notification

```dart
// Get phone number for WhatsApp
final phoneNumber = await apiService.getPhoneNumber(widget.userId);

// Send via API to get WhatsApp notification if phone is saved
await apiService.sendNotification(
  userId: widget.userId,
  phoneNumber: phoneNumber,  // ← NOW PASSING PHONE NUMBER
  title: title,
  body: body,
  sendWhatsApp: true,
  sendLocal: true,
);
```

## How to Verify the Fix

### Step 1: Ensure Phone Number is Saved

```bash
# Check database
cat server/data/db.json | jq '.users[] | select(.user_id == "your_user_id")'
```

**Should show:**
```json
{
  "user_id": "your_user_id",
  "phone_number": "+1234567890",
  "created_at": "...",
  "updated_at": "..."
}
```

**If not saved:**
1. Open Profile Screen
2. Scroll to "WhatsApp Notifications"
3. Enter phone: `+1234567890`
4. Click "Save Profile"

### Step 2: Verify Twilio Setup

```bash
# Check Twilio credentials
cat server/.env | grep TWILIO
```

**Should show:**
```
TWILIO_ACCOUNT_SID=AC3b9d3421a05a0e4099e58197fc14f7e2
TWILIO_AUTH_TOKEN=ab4f82477c331da627d01fb1dc075a73
TWILIO_WHATSAPP_NUMBER=+14155238886
```

### Step 3: Add Phone to Twilio Sandbox

**Important:** Twilio WhatsApp requires sandbox setup for testing

1. Go to Twilio Console: https://www.twilio.com/console
2. Navigate to: Messaging → WhatsApp → Sandbox
3. Add your phone number
4. Send join code to WhatsApp: `join [code]`
5. Wait for confirmation

### Step 4: Test the Fix

1. **Open Menstruation Screen**
2. **Click Notification Icon (🔔)**
3. **Select "Personalized"**
4. **Check WhatsApp for message**

### Step 5: Verify in Server Logs

Look for these messages:

```
✅ WhatsApp message sent successfully: SM...
```

Or if error:

```
❌ Error sending WhatsApp message: [error details]
```

## Complete Workflow

### For Users

1. **Add Phone Number**
   - Profile Screen → WhatsApp Notifications
   - Enter: `+1234567890`
   - Save Profile

2. **Add to Twilio Sandbox**
   - Twilio Console → WhatsApp Sandbox
   - Add phone number
   - Send join code

3. **Send Personalized Notification**
   - Menstruation Screen → Notification Icon (🔔)
   - Select "Personalized"
   - Check WhatsApp

### For Developers

**The fix ensures:**
1. ✅ Phone number is retrieved from database
2. ✅ Phone number is passed to API
3. ✅ API passes phone number to Twilio
4. ✅ Twilio sends WhatsApp message
5. ✅ User receives message

## Testing Checklist

- [ ] Phone number saved in profile
- [ ] Phone number format: `+1234567890`
- [ ] Twilio credentials in `.env`
- [ ] Phone added to Twilio sandbox
- [ ] Server restarted
- [ ] Menstruation screen opens
- [ ] Notification icon visible
- [ ] "Personalized" option available
- [ ] Click "Personalized"
- [ ] Local notification appears
- [ ] WhatsApp message received

## Troubleshooting

### WhatsApp Still Not Received

**Check these in order:**

1. **Phone Number Saved?**
   ```bash
   cat server/data/db.json | jq '.users'
   ```

2. **Phone Format Correct?**
   - Must start with `+`
   - Must be 10-15 digits
   - Example: `+1234567890`

3. **Twilio Credentials Set?**
   ```bash
   cat server/.env | grep TWILIO
   ```

4. **Phone in Sandbox?**
   - Twilio Console → WhatsApp Sandbox
   - Verify phone is listed

5. **Server Logs?**
   - Check for "WhatsApp message sent" or error

6. **API Test?**
   ```bash
   curl -X POST http://localhost:3000/api/notifications/send \
     -H "Content-Type: application/json" \
     -d '{
       "userId": "user_123",
       "phoneNumber": "+1234567890",
       "title": "Test",
       "body": "Test message",
       "sendWhatsApp": true
     }'
   ```

## Files Modified

- `mensa/lib/screens/menstruation/menstruation_home.dart`

**Change:** Added phone number retrieval in `_sendPersonalizedNotification` method

## What Changed

### Before
```dart
// Phone number NOT passed
await apiService.sendNotification(
  userId: widget.userId,
  title: title,
  body: body,
  sendWhatsApp: true,
  sendLocal: true,
);
```

### After
```dart
// Phone number NOW passed
final phoneNumber = await apiService.getPhoneNumber(widget.userId);

await apiService.sendNotification(
  userId: widget.userId,
  phoneNumber: phoneNumber,  // ← ADDED
  title: title,
  body: body,
  sendWhatsApp: true,
  sendLocal: true,
);
```

## Expected Behavior

### Success Flow

1. User clicks "Personalized"
2. System gets phone number from database
3. System generates personalized message
4. System sends to API with phone number
5. API sends to Twilio
6. Twilio sends WhatsApp message
7. User receives message
8. Success message shown in app

### Error Flow

1. User clicks "Personalized"
2. System gets phone number (if not found, skips WhatsApp)
3. System generates personalized message
4. System sends to API
5. Local notification shown
6. If WhatsApp fails, error logged but app continues
7. Success message shown (local notification sent)

## Next Steps

1. **Rebuild Flutter App**
   ```bash
   flutter clean
   flutter pub get
   flutter run
   ```

2. **Restart Backend Server**
   ```bash
   # Kill existing server
   # Restart with: npm start
   ```

3. **Test the Feature**
   - Follow testing checklist above

4. **Monitor Logs**
   - Check server logs for WhatsApp messages
   - Check Flutter logs for errors

## Support

If WhatsApp notifications still don't work:

1. Review troubleshooting section
2. Check all credentials
3. Verify phone in Twilio sandbox
4. Test API directly with cURL
5. Check server logs

## Status

✅ **Fix Applied**

The personalized notification feature now properly passes the phone number to the backend, enabling WhatsApp notifications.

## Related Documentation

- `PERSONALIZED_NOTIFICATION_FEATURE.md` - Feature guide
- `PHONE_NUMBER_SETUP.md` - Phone number setup
- `WHATSAPP_NOTIFICATION_TROUBLESHOOTING.md` - Troubleshooting
- `TWILIO_SETUP_GUIDE.md` - Twilio configuration
