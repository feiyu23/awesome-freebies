# Contributing to Awesome Freebies

First off, **thank you!** 🎉 This project exists to help people access essential services, and your contribution makes a real difference.

## 🌟 How to Contribute

There are many ways to help make this resource better:

### 1. Add a Free Service or Resource
Found a free service that's not listed? Add it!

### 2. Update Existing Information
- Payment amounts changed
- Service discontinued
- Phone number updated
- Eligibility criteria modified

### 3. Fix Errors or Broken Links
- Typos
- Dead links
- Incorrect information

### 4. Add a New Country Guide
Want to create a freebies guide for your country? Awesome!

### 5. Translate Content
Help make this resource accessible in other languages.

---

## 📝 Guidelines for Adding Resources

### What Qualifies as a "Freebie"?

✅ **Include:**
- Genuinely free services (no cost to user)
- Government assistance programs
- Community support services
- Charities and non-profits providing free aid
- Free health, education, food, housing support
- Crisis and emergency services
- Material aid programs

❌ **Don't Include:**
- Services with hidden costs or fees
- "Free trials" that require credit cards
- Commercial products or paid services
- Affiliate marketing or promotional content
- Unverified or potentially fraudulent programs

### Quality Standards

All contributions should:

1. **Be Verified** - Only add programs you can verify exist
2. **Provide Details** - Include:
   - Program name
   - What it provides
   - Eligibility criteria
   - How to access (phone, website, location)
   - Coverage area (state, national, etc.)
3. **Use Official Sources** - Link to government or official websites when possible
4. **Be Current** - Check that programs are still active
5. **Be Clear** - Write in plain language that's easy to understand

---

## 🔄 How to Submit Changes

### Option 1: Submit an Issue (Easiest)

If you're not comfortable with Git/GitHub:

1. Go to [Issues](https://github.com/feiyu23/awesome-freebies/issues)
2. Click "New Issue"
3. Describe what you want to add/change
4. We'll handle the technical part!

**Issue Template Example:**
```
**Type**: Add new resource / Update existing / Fix error / Other

**Country**: Australia / USA / UK / etc.

**Category**: Food / Health / Housing / etc.

**Details**:
- Program name:
- What it provides:
- Eligibility:
- Website:
- Phone:
- Notes:
```

### Option 2: Submit a Pull Request (Preferred)

If you're comfortable with Git:

1. **Fork** this repository
2. **Clone** your fork locally
3. **Create a branch**: `git checkout -b add-resource-name`
4. **Make your changes**
5. **Commit**: `git commit -m "Add [Resource Name] to [Country/Category]"`
6. **Push**: `git push origin add-resource-name`
7. **Open a Pull Request**

---

## 📂 File Structure

```
awesome-freebies/
├── README.md                    # Main overview page
├── CONTRIBUTING.md              # This file
├── LICENSE                      # MIT License
├── CODE_OF_CONDUCT.md          # Community standards
└── countries/
    ├── australia.md            # Full Australian guide
    ├── usa.md                  # (Future) US guide
    ├── uk.md                   # (Future) UK guide
    └── canada.md               # (Future) Canadian guide
```

### Adding to an Existing Country Guide

1. Open the relevant country file (e.g., `countries/australia.md`)
2. Find the appropriate category section
3. Add your resource following the existing format
4. Maintain alphabetical order within categories where possible

**Example Format:**
```markdown
#### **Program Name** 🏠
- **What**: Brief description of what the program provides
- **Services**: Specific services offered (bulleted list)
- **Eligibility**: Who can access this
- **Coverage**: State/national coverage
- **Contact**: Phone number, website
- **🔗 Website**: [programname.org](https://programname.org)
```

### Starting a New Country Guide

1. Create a new file: `countries/[country-name].md`
2. Use the structure from `australia.md` as a template
3. Include these main sections:
   - Government Payments & Benefits
   - Food Services & Relief
   - Housing & Shelter
   - Health & Mental Health Support
   - Education & Training
   - Crisis & Emergency Support
4. Add your country to the main `README.md` under "Other Countries"

---

## ✍️ Writing Style Guide

### Tone
- **Clear & Direct** - Avoid jargon
- **Compassionate** - Remember, people using this may be in crisis
- **Factual** - Stick to verified information
- **Inclusive** - Use accessible language

### Format
- **Headers**: Use emoji + descriptive titles
- **Lists**: Use bullets or tables for clarity
- **Links**: Always include official sources
- **Data**: Include dates for statistics
- **Contact**: Provide multiple contact methods when available

### Examples

✅ **Good:**
```markdown
## 🍽️ Free Food Services

### **Foodbank Australia** 🥫
- **What**: Australia's largest hunger relief charity
- **Services**: Connects people to local food relief via postcode search
- **Coverage**: All states and territories
- **Scale**: 92 million meals sourced annually (2024)
- **🔗 Website**: [foodbank.org.au](https://www.foodbank.org.au)
- **Find Help**: Use Service Finder with your postcode
```

❌ **Avoid:**
```markdown
Foodbank - they give out food, check their website
```

---

## 🔍 Review Process

All submissions go through review to ensure:

1. **Accuracy** - Information is correct and current
2. **Legitimacy** - Programs are real and trustworthy
3. **Relevance** - Fits the scope of "freebies"
4. **Format** - Follows style guidelines
5. **Completeness** - Includes necessary details

**Review timeline**: We aim to review within 48 hours.

---

## 📊 Data Sources & Verification

### Preferred Sources (in order)
1. **Official government websites** (e.g., servicesaustralia.gov.au)
2. **Registered charity websites** (e.g., foodbank.org.au)
3. **Official program documentation**
4. **Recent media reports** (with verification)

### How to Verify
- Check official website still exists and is active
- Call contact numbers to confirm they're correct
- Verify program hasn't been discontinued
- Check eligibility criteria haven't changed
- Look for recent news about the program

### Red Flags (Do Not Add)
- ❌ No official website or contact information
- ❌ Requires payment or "processing fees"
- ❌ Poor grammar/spelling on official site (scam indicator)
- ❌ Can't verify the organization exists
- ❌ Promises sound too good to be true

---

## 🌍 Translation Guidelines

Want to translate a country guide?

1. Create a new file: `countries/[country-code]_[language].md`
   - Example: `australia_zh.md` (Chinese)
   - Example: `australia_es.md` (Spanish)
2. Translate all content while keeping:
   - Original structure
   - Official program names (don't translate these)
   - Links to English official sources
3. Add a note at top: "This is a translation. For official information, visit [original website]"
4. Include translation credit

---

## 💬 Communication

- **Questions?** [Start a discussion](https://github.com/feiyu23/awesome-freebies/discussions)
- **Found an issue?** [Report it](https://github.com/feiyu23/awesome-freebies/issues)
- **Want to chat?** Use GitHub discussions

---

## 🏆 Recognition

Contributors will be:
- Listed in commit history
- Acknowledged in releases
- Thanked in README (for significant contributions)

---

## 📜 Code of Conduct

This project follows a **Code of Conduct** that all contributors are expected to uphold. Please see [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).

**In short**:
- Be respectful and inclusive
- Focus on helping people
- Assume good intentions
- No harassment or discrimination

---

## ❓ FAQ

### Q: I'm not technical. Can I still contribute?
**A:** Absolutely! Submit an issue with the information, and we'll add it for you.

### Q: Can I add resources from my organization?
**A:** Yes, as long as they're genuinely free and meet our guidelines.

### Q: What if information becomes outdated?
**A:** Please submit an update! We rely on the community to keep this current.

### Q: Can I use this data for my own project?
**A:** Yes! It's MIT licensed. Just credit the source and share improvements back.

### Q: How do I know my contribution was accepted?
**A:** You'll get a notification when your PR is merged or issue is resolved.

---

## 🙏 Thank You

Every contribution, no matter how small, helps people access essential services they might not have known existed.

**You're making a difference.** ❤️

---

**Ready to contribute?** [Open an issue](https://github.com/feiyu23/awesome-freebies/issues) or [submit a PR](https://github.com/feiyu23/awesome-freebies/pulls)!
