# 📝 Google Form Template - Submit a Food Pantry

> 直接复制粘贴到Google Forms创建社区提交表单

---

## 📋 表单设置

**表单标题**：
```
Submit a Community Food Pantry - Awesome Freebies
```

**表单描述**：
```
Help us expand Australia's most comprehensive free food pantry directory!

Please provide accurate, verified information about a community food pantry, emergency food relief service, or free food distribution point in your area.

All submissions will be reviewed within 48 hours before being added to our public database.

✅ What we accept:
- 24/7 outdoor food pantries
- Indoor community pantries
- Emergency food relief centers
- Free food markets/distributions
- Food banks and rescue services

❌ What we don't accept:
- Commercial food services
- Paid meal services
- Food swap groups (without pantry component)
```

---

## 📝 表单问题（按顺序创建）

### Section 1: About You

---

#### Question 1
**Question**: Your Name
**Type**: Short answer
**Required**: Yes
**Description**: So we can thank you for your contribution!

---

#### Question 2
**Question**: Your Email (optional)
**Type**: Short answer
**Required**: No
**Validation**: Email format
**Description**: In case we need to verify details with you. We won't share or publish this.

---

### Section 2: Pantry Location

---

#### Question 3
**Question**: State/Territory
**Type**: Dropdown
**Required**: Yes
**Options**:
```
Victoria (VIC)
New South Wales (NSW)
Queensland (QLD)
South Australia (SA)
Western Australia (WA)
Tasmania (TAS)
Northern Territory (NT)
Australian Capital Territory (ACT)
```

---

#### Question 4
**Question**: Suburb
**Type**: Short answer
**Required**: Yes
**Description**: e.g., Ringwood, Box Hill, Camberwell
**Validation**: None

---

#### Question 5
**Question**: Pantry Name
**Type**: Short answer
**Required**: Yes
**Description**: Official name of the pantry or organization running it
**Example**: Eastern Food Rescue Free Pantry

---

#### Question 6
**Question**: Full Street Address
**Type**: Paragraph
**Required**: Yes
**Description**: Complete address including street number, street name, suburb, state, and postcode
**Example**: 49-53 Wantirna Road, Ringwood VIC 3134

---

#### Question 7
**Question**: Postcode
**Type**: Short answer
**Required**: Yes
**Validation**: Number, Length = 4
**Description**: 4-digit Australian postcode

---

### Section 3: Pantry Details

---

#### Question 8
**Question**: What type of food assistance is provided?
**Type**: Multiple choice
**Required**: Yes
**Options**:
```
○ 24/7 free pantry (outdoor cabinet, anyone can access anytime)
○ Indoor community pantry (set opening hours, walk-in welcome)
○ Emergency food relief (appointment or referral required)
○ Food parcels/hampers (pickup at certain times)
○ Weekly community pantry (specific day/time each week)
○ Free food market/distribution event
○ Food bank (membership or registration required)
○ Other (please describe in "Additional Notes" below)
```

---

#### Question 9
**Question**: Opening Hours / Access Details
**Type**: Paragraph
**Required**: Yes
**Description**: When and how people can access this service
**Examples**:
```
- "24/7 outdoor access, no appointment needed"
- "Monday-Friday 10:00-15:00"
- "Tuesday 9:00-12:00, appointment required, call (03) 1234 5678"
- "Every Thursday 10:30-11:00am"
```

---

#### Question 10
**Question**: Contact Phone Number (if available)
**Type**: Short answer
**Required**: No
**Description**: Public contact number for this pantry (if available)
**Example**: (03) 1234 5678 or 0412 345 678

---

#### Question 11
**Question**: Contact Email (if available)
**Type**: Short answer
**Required**: No
**Validation**: Email format
**Description**: Public email address for this pantry (if available)

---

#### Question 12
**Question**: Website (if available)
**Type**: Short answer
**Required**: No
**Validation**: URL format
**Description**: Official website, Facebook page, or council listing
**Example**: https://www.easternfoodrescue.org

---

### Section 4: Verification & Additional Info

---

#### Question 13
**Question**: How do you know about this pantry?
**Type**: Multiple choice
**Required**: Yes
**Options**:
```
○ I run/volunteer at this pantry
○ I use this pantry regularly
○ I found it on an official council/government website
○ I found it on the organization's website
○ Community member told me about it
○ Other
```

---

#### Question 14
**Question**: Source URL (where you found this information)
**Type**: Short answer
**Required**: Yes
**Validation**: URL format (if possible)
**Description**: Link to council website, organization's page, Facebook, or other verifiable source
**Examples**:
```
- https://www.knox.vic.gov.au/food-relief
- https://www.facebook.com/EasternFoodRescue
- https://localfoodconnect.org.au/local-directory/16192/
```

---

#### Question 15
**Question**: Any additional notes?
**Type**: Paragraph
**Required**: No
**Description**: e.g., eligibility requirements, special services, languages supported, items available, etc.
**Examples**:
```
- "Only for Knox residents"
- "Need to bring ID and proof of address"
- "Fresh fruit and veg available Wednesdays"
- "Halal food available"
- "Mandarin and Vietnamese speakers available"
```

---

## ⚙️ Form Settings

### General Settings
- [x] **Collect email addresses**: Yes (to contact submitters if needed)
- [ ] **Limit to 1 response**: No (allow multiple submissions)
- [ ] **Respondents can edit after submit**: No

### Presentation Settings

**Progress bar**: Show
**Shuffle question order**: No
**Show link to submit another response**: Yes

**Confirmation message**:
```
🎉 Thank you for helping expand Awesome Freebies!

Your pantry submission has been received and will be reviewed within 48 hours.

✅ What happens next:
1. Our team will verify the information
2. If approved, it will appear on our public database
3. If we need clarification, we'll email you

📊 View all verified pantries:
https://github.com/feiyu23/awesome-freebies/blob/main/countries/australia.md

💚 Help us reach more people - share this form with your community!
```

---

## 🔗 Connect to Google Sheet

### After creating the form:

1. Click **Responses** tab
2. Click green **Google Sheets** icon
3. Select **Select existing spreadsheet**
4. Choose: `Awesome Freebies - Food Pantries Database`
5. Select sheet: `Pending Review`

Now all submissions auto-populate the Pending Review sheet!

---

## 📧 Optional: Set up Email Notifications

### Method 1: Form Notifications (Simple)
1. In Google Form → **Responses** tab
2. Click **three dots menu** (⋮)
3. Select **Get email notifications for new responses**

You'll get an email every time someone submits!

### Method 2: Apps Script (Advanced, custom message)

See [GOOGLE_SHEETS_SETUP_GUIDE.md](./GOOGLE_SHEETS_SETUP_GUIDE.md) Section 8 for Apps Script code.

---

## 🎨 Customize Theme (Optional)

1. Click **Customize theme** (palette icon)
2. **Header**: Upload Awesome Freebies banner image
3. **Theme color**: #FF6B6B (coral red - warm, welcoming)
4. **Background color**: #FAFAFA (off-white)
5. **Font style**: Nunito or Inter

---

## 🔗 Share the Form

### Public link:
```
https://forms.gle/YOUR_FORM_ID
```

**Where to share**:
- ✅ awesome-freebies GitHub README
- ✅ Website "Submit a Pantry" button
- ✅ Social media posts
- ✅ Community Facebook groups
- ✅ Local council community pages
- ✅ Email to local charities/NFPs

**Suggested social post**:
```
🍽️ Know a free food pantry in your area?

Help us build Australia's most comprehensive directory of community food pantries!

Submit it here (2 min): [YOUR_FORM_LINK]

Already listed 24+ pantries in Melbourne East - let's expand nationwide! 🇦🇺

#AustraliaFreebies #CommunitySupport #FoodRelief
```

---

## ✅ Testing the Form

Before going public:
1. Submit a test entry yourself
2. Check it appears in `Pending Review` sheet
3. Verify all fields captured correctly
4. Test the approval workflow (move to Live Pantries)
5. Fix any issues

---

## 📊 Analytics (Optional)

Google Forms provides basic analytics:
- Response count
- Response rate over time
- Individual question summaries

To view:
1. In Form → **Responses** tab
2. Click **Summary** or **Individual**

---

🦊 Generated with Sisi - Ready to launch!
