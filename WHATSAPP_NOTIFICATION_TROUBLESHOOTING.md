# WhatsApp Notification Troubleshooting Guide

## Issue: Not Receiving WhatsApp Notifications

### Root Cause Analysis

The personalized notification feature sends WhatsApp messages, but they may not be received due to several reasons:

## Checklist

### 1. ✅ Phone Number Setup

**Verify phone number is saved:**

```bash
# Check if phone number is in database
cat server/data/db.json | jq '.users[] | select(.user_id == "your_user_id")'
```

**Expected output:**
```json
{
  "user_id": "your_user_id",
  "phone_number": "+1234567890",
  "created_at": "...",
  "updated_at": "..."
}
```

**If phone number is missing:**
1. Open Profile Screen
2. Scroll to "WhatsApp Notifications" section
3. Enter phone number in format: `+1234567890`
4. Click "Save Profile"
5. Verify success message

### 2. ✅ Phone Number Format

**Valid formats:**
- `+1234567890` (USA)
- `+919876543210` (India)
- `+441234567890` (UK)

**Invalid formats:**
- `1234567890` (missing +)
- `+1 234 567 890` (has spaces)
- `+1-234-567-890` (has dashes)

### 3. ✅ Twilio Configuration

**Check .env file:**

```bash
cat server/.env | grep TWILIO
```

**Should show:**
```
TWILIO_ACCOUNT_SID=AC3b9d3421a05a0e4099e58197fc14f7e2
TWILIO_AUTH_TOKEN=ab4f82477c331da627d01fb1dc075a73
TWILIO_WHATSAPP_NUMBER=+14155238886
```

**If missing or incorrect:**
1. Get credentials from Twilio Console: https://www.twilio.com/console
2. Update `.env` file
3. Restart server

### 4. ✅ Twilio Sandbox Setup

**Important:** Twilio WhatsApp uses a sandbox for testing.

**To receive messages:**
1. Go to Twilio Console
2. Navigate to Messaging → WhatsApp → Sandbox
3. Add your phone number to the sandbox
4. Send the join code to your WhatsApp number
5. Wait for confirmation

**Sandbox join code format:**
```
Send to +14155238886:
join [code]
```

### 5. ✅ Server Logs

**Check server logs for WhatsApp sending:**

```bash
# Look for these messages:
# ✅ WhatsApp message sent successfully
# ❌ Error sending WhatsApp message
# 📱 Sending WhatsApp message to [phone]
```

**If you see errors:**
- Check Twilio credentials
- Verify phone number format
- Check internet connection
- Verify Twilio account has credits

### 6. ✅ API Call Verification

**Test the notification API directly:**

```bash
curl -X POST http://localhost:3000/api/notifications/send \
  -H "Content-Type: application/json" \
  -d '{
    "userId": "user_123",
    "phoneNumber": "+1234567890",
    "title": "Test",
    "body": "Test WhatsApp message",
    "sendWhatsApp": true,
    "sendLocal": false
  }'
```

**Expected response:**
```json
{
  "success": true,
  "results": {
    "whatsapp": {
      "success": true,
      "messageId": "SM..."
    }
  }
}
```

### 7. ✅ Flutter App Integration

**Verify phone number is being passed:**

In `menstruation_home.dart`, the `_sendPersonalizedNotification` method should:

1. Get phone number: `final phoneNumber = await apiService.getPhoneNumber(widget.userId);`
2. Pass to API: `phoneNumber: phoneNumber,`

**Check Flutter logs:**
```
✅ Personalized notification sent!
Check WhatsApp if phone number is saved.
```

## Common Issues & Solutions

### Issue 1: "Twilio not configured"

**Cause:** Missing or incorrect Twilio credentials

**Solution:**
1. Check `.env` file has all three Twilio variables
2. Verify credentials from Twilio Console
3. Restart server
4. Try again

### Issue 2: "Invalid phone number format"

**Cause:** Phone number doesn't start with +

**Solution:**
1. Update phone number in profile
2. Use format: `+1234567890`
3. Save profile
4. Try again

### Issue 3: "Phone number not found"

**Cause:** Phone number not saved in database

**Solution:**
1. Open Profile Screen
2. Add phone number in "WhatsApp Notifications" section
3. Click "Save Profile"
4. Verify success message
5. Try sending notification again

### Issue 4: Message sent but not received

**Cause:** Phone number not in Twilio sandbox

**Solution:**
1. Go to Twilio Console
2. Add phone number to WhatsApp sandbox
3. Send join code to WhatsApp
4. Wait for confirmation
5. Try again

### Issue 5: "Error sending WhatsApp message"

**Cause:** Twilio API error

**Solution:**
1. Check Twilio account status
2. Verify account has credits
3. Check phone number format
4. Check internet connection
5. Try again

## Testing Steps

### Step 1: Verify Phone Number

```bash
# Check database
cat server/data/db.json | jq '.users'

# Should show your phone number
```

### Step 2: Test API Directly

```bash
# Send test notification
curl -X POST http://localhost:3000/api/notifications/send \
  -H "Content-Type: application/json" \
  -d '{
    "userId": "test_user",
    "phoneNumber": "+1234567890",
    "title": "Test",
    "body": "Test message",
    "sendWhatsApp": true
  }'
```

### Step 3: Check Server Logs

```bash
# Look for:
# ✅ WhatsApp message sent successfully
# or
# ❌ Error sending WhatsApp message
```

### Step 4: Test from App

1. Open Menstruation Screen
2. Click notification icon (🔔)
3. Select "Personalized"
4. Check WhatsApp

## Debugging Checklist

- [ ] Phone number saved in profile
- [ ] Phone number format is correct (+1234567890)
- [ ] Twilio credentials in .env
- [ ] Phone number added to Twilio sandbox
- [ ] Server restarted after .env changes
- [ ] Internet connection working
- [ ] Twilio account has credits
- [ ] API test returns success
- [ ] Server logs show "WhatsApp message sent"
- [ ] WhatsApp message received

## Quick Test

```bash
# 1. Add phone number to profile
# 2. Run this command
curl -X POST http://localhost:3000/api/notifications/send \
  -H "Content-Type: application/json" \
  -d '{
    "userId": "user_123",
    "phoneNumber": "+1234567890",
    "title": "🌸 Test",
    "body": "This is a test WhatsApp message",
    "sendWhatsApp": true
  }'

# 3. Check WhatsApp for message
# 4. Check server logs for success/error
```

## Support

If WhatsApp notifications still don't work:

1. Check all items in debugging checklist
2. Review server logs for errors
3. Verify Twilio credentials
4. Test API directly with cURL
5. Check Twilio account status
6. Verify phone number in sandbox

## Related Documentation

- `PHONE_NUMBER_SETUP.md` - Phone number setup
- `TWILIO_SETUP_GUIDE.md` - Twilio configuration
- `PERSONALIZED_NOTIFICATION_FEATURE.md` - Feature guide

## Status

✅ **Troubleshooting Guide Complete**

Use this guide to debug WhatsApp notification issues.
