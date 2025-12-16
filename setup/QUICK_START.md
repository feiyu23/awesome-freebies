# 🚀 5分钟快速开始 - Google Sheets版

> 最简版本，让你立即开始！详细版请看 [GOOGLE_SHEETS_SETUP_GUIDE.md](./GOOGLE_SHEETS_SETUP_GUIDE.md)

---

## ⚡ 第一步：创建Google Sheet（2分钟）

1. 访问 [Google Sheets](https://sheets.google.com)
2. 新建空白表格，命名：`Awesome Freebies - Food Pantries`
3. 创建3个Tab：
   - `Live Pantries` （主数据）
   - `Pending Review` （待审核）
   - `Archive` （归档）

---

## 📊 第二步：设置字段（1分钟）

在 `Live Pantries` 第1行粘贴：

```
ID	State	Suburb	Name	Address	Postcode	Type	Hours/Access	Phone	Email	Website	Source URL	Verified Date	Verified By	Status	Notes	Latitude	Longitude
```

**必填字段**：State, Suburb, Name, Address, Postcode, Type, Source URL, Verified Date, Status

---

## 📥 第三步：导入现有数据（30秒）

1. 下载这个文件：`/Volumes/sparksverse/awesome-freebies/data/food-pantries-vic-melbourne-east.csv`
2. 在Google Sheet，**File** → **Import** → **Upload**
3. 选择该CSV文件
4. Import location: **Replace current sheet**
5. 点击 **Import data**

搞定！24个pantry数据已导入~ ✅

---

## 📝 第四步：创建Google Form（2分钟）

1. 访问 [Google Forms](https://forms.google.com)
2. 新建表单，命名：`Submit a Food Pantry - Awesome Freebies`
3. 添加以下问题（复制粘贴问题标题即可）：

```
1. Your Name (Short answer, Required)
2. Your Email (Short answer, optional)
3. State/Territory (Dropdown: VIC, NSW, QLD, SA, WA, TAS, NT, ACT - Required)
4. Suburb (Short answer, Required)
5. Pantry Name (Short answer, Required)
6. Full Street Address (Paragraph, Required)
7. Postcode (Short answer, Required)
8. What type of pantry is this? (Multiple choice, Required)
   - 24/7 free pantry
   - Indoor community pantry
   - Emergency food relief
   - Food parcels
   - Other
9. Opening Hours / Access Details (Paragraph, Required)
10. Phone Number (Short answer, optional)
11. Website (Short answer, optional)
12. Where did you find this information? (Paragraph, Required)
13. Any additional notes? (Paragraph, optional)
```

4. 点击 **Responses** → 点击绿色Google Sheets图标
5. 选择 **Select existing spreadsheet** → 选择刚才创建的Sheet
6. 选择 `Pending Review` Tab

完成！现在提交会自动进入待审核表~ ✅

---

## 🔗 第五步：获取公开链接（30秒）

1. 在Google Sheet，点击右上角 **Share**
2. 设置为：**Anyone with the link** → **Viewer**
3. 复制链接

这个链接可以公开分享！

**只读链接格式**：
```
https://docs.google.com/spreadsheets/d/YOUR_SHEET_ID/edit#gid=0&rm=minimal
```

---

## ✅ 完成！你现在有：

- ✅ 24个已验证的Melbourne东区pantry数据
- ✅ 社区提交表单（Google Form）
- ✅ 公开只读链接（可以嵌入网站或分享）
- ✅ 审核工作流（Pending Review → Live）

---

## 🎯 下一步（可选）

### 设置数据验证（防止输入错误）

在 `Live Pantries` 表：

**State列（B列）**：
- 选中B2:B1000
- Data → Data validation
- Criteria: List of items
- 输入：`VIC, NSW, QLD, SA, WA, TAS, NT, ACT`

**Type列（G列）**：
- 选中G2:G1000
- Data → Data validation
- Criteria: List of items
- 输入：`24/7 free pantry, Indoor community pantry, Emergency relief + pantry, Food parcels, Weekly community pantry`

**Status列（O列）**：
- 选中O2:O1000
- Data → Data validation
- Criteria: List of items
- 输入：`Active, Temporarily Closed, Needs Verification, Permanently Closed`

---

## 🔄 日常使用

### 审核新提交
1. 查看 `Pending Review` 表
2. 验证信息准确性（Google地址、网站等）
3. 复制到 `Live Pantries` 表
4. 填写 `Verified Date`, `Verified By`, `Status`

### 更新现有数据
- 直接在 `Live Pantries` 表编辑
- 更新 `Verified Date`
- 如果pantry关闭，修改 `Status` 为 `Permanently Closed` 并移到 `Archive`

---

## 🌐 集成到网站（Next.js）

### 方法1: Google Sheets API（实时同步）

```bash
npm install googleapis
```

```javascript
// lib/getPantries.js
import { google } from 'googleapis';

export async function getPantries() {
  const auth = new google.auth.GoogleAuth({
    credentials: {
      client_email: process.env.GOOGLE_CLIENT_EMAIL,
      private_key: process.env.GOOGLE_PRIVATE_KEY.replace(/\\n/g, '\n'),
    },
    scopes: ['https://www.googleapis.com/auth/spreadsheets.readonly'],
  });

  const sheets = google.sheets({ version: 'v4', auth });
  const response = await sheets.spreadsheets.values.get({
    spreadsheetId: process.env.GOOGLE_SHEET_ID,
    range: 'Live Pantries!A2:R',
  });

  return response.data.values.map(row => ({
    id: row[0],
    state: row[1],
    suburb: row[2],
    name: row[3],
    address: row[4],
    postcode: row[5],
    type: row[6],
    hours: row[7],
    phone: row[8],
    website: row[10],
    sourceUrl: row[11],
    status: row[14],
  }));
}
```

### 方法2: 导出CSV（简单方式）

1. File → Download → CSV
2. 保存到 `public/data/food-pantries.csv`
3. 每次更新后重新导出

---

## 📧 获取帮助

- 详细指南：[GOOGLE_SHEETS_SETUP_GUIDE.md](./GOOGLE_SHEETS_SETUP_GUIDE.md)
- 问题反馈：[GitHub Issues](https://github.com/feiyu23/awesome-freebies/issues)

---

🦊 Generated with Sisi - 5分钟搞定！
