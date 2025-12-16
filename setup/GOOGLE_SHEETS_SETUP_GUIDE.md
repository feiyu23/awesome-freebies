# 🍽️ Awesome Freebies - Google Sheets Setup Guide

> 完整的Google Sheets + Google Forms设置指南，零技术门槛！

---

## 📊 第一步：创建主数据表（Food Pantries Master Database）

### 1. 创建新的Google Sheet

1. 访问 [Google Sheets](https://sheets.google.com)
2. 点击 **Blank** 创建新表格
3. 命名为：`Awesome Freebies - Food Pantries Database`

### 2. 设置工作表标签（Tabs）

创建以下4个工作表（Sheet Tabs）：

#### Tab 1: `Live Pantries` （主数据表）
这是公开显示的已验证pantry列表

#### Tab 2: `Pending Review` （待审核）
社区通过Google Form提交的新pantry，等待审核

#### Tab 3: `Archive` （归档）
已关闭或过期的pantry记录

#### Tab 4: `Data Dictionary` （字段说明）
数据字典，说明每个字段的含义

---

## 📋 第二步：设置字段（Columns）

### `Live Pantries` 表字段设置

**第1行（Header Row）**粘贴以下内容：

```
ID | State | Suburb | Name | Address | Postcode | Type | Hours/Access | Phone | Email | Website | Source URL | Verified Date | Verified By | Status | Notes | Latitude | Longitude
```

**字段详细说明**：

| 字段 | 类型 | 必填 | 说明 | 示例 |
|------|------|------|------|------|
| **ID** | 自动编号 | ✅ | 唯一标识符 | `VIC-001` |
| **State** | 下拉菜单 | ✅ | 州/领地 | `VIC`, `NSW`, `QLD` |
| **Suburb** | 文本 | ✅ | 城区名 | `Ringwood` |
| **Name** | 文本 | ✅ | Pantry名称 | `Eastern Food Rescue Free Pantry` |
| **Address** | 文本 | ✅ | 完整街道地址 | `49-53 Wantirna Road` |
| **Postcode** | 数字（4位） | ✅ | 邮编 | `3134` |
| **Type** | 下拉菜单 | ✅ | Pantry类型 | `24/7 free pantry`, `Indoor pantry`, `Emergency relief` |
| **Hours/Access** | 文本 | ⚠️ | 开放时间/访问方式 | `Outdoor cabinet, bread, fruit, veg anytime` |
| **Phone** | 文本 |  | 联系电话 | `(03) 1234 5678` |
| **Email** | 邮箱格式 |  | 联系邮箱 | `info@pantry.org.au` |
| **Website** | URL格式 |  | 官方网站 | `https://www.easternfoodrescue.org` |
| **Source URL** | URL格式 | ✅ | 数据来源链接 | `https://council.vic.gov.au/food-guide` |
| **Verified Date** | 日期 | ✅ | 最后验证日期 | `2025-12-16` |
| **Verified By** | 文本 |  | 验证人 | `OzSparkHub Team`, `Community Volunteer` |
| **Status** | 下拉菜单 | ✅ | 状态 | `Active`, `Temporarily Closed`, `Needs Verification` |
| **Notes** | 文本 |  | 备注 | `需要预约`, `仅限Knox居民` |
| **Latitude** | 数字 |  | 纬度（用于地图） | `-37.8142` |
| **Longitude** | 数字 |  | 经度（用于地图） | `145.2289` |

---

## 🎨 第三步：设置数据验证（Data Validation）

### 为下拉菜单字段添加数据验证

#### **State 字段（B列）**
1. 选中B2:B1000（State列）
2. 数据 → 数据验证
3. 条件：列表（来自范围）
4. 输入选项：
```
VIC
NSW
QLD
SA
WA
TAS
NT
ACT
```

#### **Type 字段（G列）**
1. 选中G2:G1000（Type列）
2. 数据 → 数据验证
3. 条件：列表（来自范围）
4. 输入选项：
```
24/7 free pantry
Indoor community pantry
Emergency relief + pantry
Food parcels
Weekly community pantry
Outdoor cupboard
Mixed food relief
```

#### **Status 字段（O列）**
1. 选中O2:O1000（Status列）
2. 数据 → 数据验证
3. 条件：列表（来自范围）
4. 输入选项：
```
Active
Temporarily Closed
Needs Verification
Permanently Closed
```

---

## 🎯 第四步：设置公式（Formulas）

### ID自动生成（A列）

在 `A2` 单元格输入公式：
```excel
=IF(B2<>"", B2&"-"&TEXT(ROW()-1,"000"), "")
```

然后向下拖拽填充到A1000

**说明**：自动生成如 `VIC-001`, `NSW-002` 的ID

### 条件格式（Conditional Formatting）

#### 1. 标记需要验证的条目（红色）
- 选中整个数据范围（A2:R1000）
- 格式 → 条件格式
- 条件：自定义公式为 `=$O2="Needs Verification"`
- 格式：背景色浅红色

#### 2. 标记已关闭的条目（灰色）
- 选中整个数据范围（A2:R1000）
- 格式 → 条件格式
- 条件：自定义公式为 `=OR($O2="Temporarily Closed", $O2="Permanently Closed")`
- 格式：背景色灰色，文字删除线

#### 3. 标记超过6个月未验证的条目（橙色）
- 选中整个数据范围（A2:R1000）
- 格式 → 条件格式
- 条件：自定义公式为 `=AND($M2<>"", TODAY()-$M2>180, $O2="Active")`
- 格式：背景色浅橙色

---

## 📝 第五步：设置"Pending Review"工作表

这个表接收来自Google Form的提交

**字段（和Live Pantries一样，加上额外字段）**：

```
Timestamp | Submitter Name | Submitter Email | State | Suburb | Name | Address | Postcode | Type | Hours/Access | Phone | Email | Website | Source URL | Additional Notes | Approval Status | Reviewed By | Review Notes
```

**额外字段说明**：
- **Timestamp**: Google Form自动填充
- **Submitter Name**: 提交者姓名
- **Submitter Email**: 提交者邮箱（方便联系核实）
- **Approval Status**: `Pending`, `Approved`, `Rejected`, `Needs More Info`
- **Reviewed By**: 审核人员
- **Review Notes**: 审核备注

---

## 🔐 第六步：设置权限

### Live Pantries表
1. 点击右上角 **Share**
2. 设置为：**Anyone with the link can VIEW**
3. 取消勾选 **Editors can change permissions and share**
4. 复制只读链接 → 这个链接可以公开分享

### Pending Review表
- 设置为：**Restricted** (只有小鱼和审核团队能看)

### 公开链接示例
```
https://docs.google.com/spreadsheets/d/YOUR_SHEET_ID/edit?usp=sharing
```

对外发布时用只读链接：
```
https://docs.google.com/spreadsheets/d/YOUR_SHEET_ID/edit#gid=0&rm=minimal
```

---

## 📋 第七步：创建Google Form（社区提交表单）

### 1. 创建新表单
1. 访问 [Google Forms](https://forms.google.com)
2. 点击 **Blank** 创建新表单
3. 命名为：`Submit a Community Food Pantry - Awesome Freebies`

### 2. 表单问题设置

#### **Section 1: 关于您（About You）**

**Question 1**: Your Name
- Type: Short answer
- Required: Yes

**Question 2**: Your Email (optional, in case we need to verify details)
- Type: Short answer (Email validation)
- Required: No

---

#### **Section 2: Pantry基本信息（Pantry Basic Information）**

**Question 3**: State/Territory
- Type: Dropdown
- Options: `VIC`, `NSW`, `QLD`, `SA`, `WA`, `TAS`, `NT`, `ACT`
- Required: Yes

**Question 4**: Suburb
- Type: Short answer
- Required: Yes
- Example: `Ringwood, Box Hill, Camberwell`

**Question 5**: Pantry Name
- Type: Short answer
- Required: Yes
- Example: `Eastern Food Rescue Free Pantry`

**Question 6**: Full Street Address
- Type: Paragraph
- Required: Yes
- Example: `49-53 Wantirna Road, Ringwood VIC 3134`

**Question 7**: Postcode
- Type: Short answer (Number validation, 4 digits)
- Required: Yes

---

#### **Section 3: Pantry详细信息（Pantry Details）**

**Question 8**: What type of pantry is this?
- Type: Multiple choice
- Options:
  - `24/7 free pantry (outdoor cabinet, anyone can access anytime)`
  - `Indoor community pantry (set opening hours, walk-in)`
  - `Emergency food relief (appointment or referral required)`
  - `Food parcels/hampers (pickup at certain times)`
  - `Weekly community pantry (specific day/time)`
  - `Other (please describe below)`
- Required: Yes

**Question 9**: Opening Hours / Access Details
- Type: Paragraph
- Required: Yes
- Example: `Monday-Friday 10:00-15:00` or `24/7 outdoor access` or `Tuesday 9:00-12:00, appointment required`

**Question 10**: Phone Number (if available)
- Type: Short answer
- Required: No

**Question 11**: Email (if available)
- Type: Short answer (Email validation)
- Required: No

**Question 12**: Website (if available)
- Type: Short answer (URL validation)
- Required: No

---

#### **Section 4: 验证信息（Verification）**

**Question 13**: Where did you find this information? (Please provide a source)
- Type: Paragraph
- Required: Yes
- Example: `Council website: https://...`, `I work there`, `I use this pantry regularly`

**Question 14**: Any additional notes? (e.g., eligibility requirements, special services, languages supported)
- Type: Paragraph
- Required: No

---

### 3. 表单设置（Form Settings）

点击右上角 **Settings** ⚙️

#### General
- ✅ Collect email addresses: **Yes**
- ✅ Limit to 1 response: **No** (允许多次提交)
- ✅ Respondents can edit after submit: **No**

#### Presentation
- Confirmation message:
  ```
  Thank you for helping us expand the Awesome Freebies directory!

  Your submission has been received and will be reviewed within 48 hours.

  If approved, it will appear on our website: https://github.com/feiyu23/awesome-freebies
  ```

---

### 4. 连接Form到Sheet

1. 在Google Form，点击 **Responses** 标签
2. 点击右上角绿色 **Google Sheets图标**
3. 选择 **Select existing spreadsheet**
4. 选择你创建的 `Awesome Freebies - Food Pantries Database`
5. 选择 `Pending Review` 工作表

现在所有表单提交会自动进入 `Pending Review` 表！

---

## 🤖 第八步：Apps Script自动化（可选，高级功能）

### 自动发送审核提醒邮件

1. 在Google Sheet，点击 **Extensions** → **Apps Script**
2. 删除默认代码，粘贴以下代码：

```javascript
function onFormSubmit(e) {
  // 当有新提交时自动发邮件提醒
  var sheet = SpreadsheetApp.getActiveSpreadsheet().getSheetByName("Pending Review");
  var lastRow = sheet.getLastRow();
  var pantryName = sheet.getRange(lastRow, 6).getValue(); // Name字段
  var suburb = sheet.getRange(lastRow, 5).getValue(); // Suburb字段

  // 发送邮件给审核团队
  MailApp.sendEmail({
    to: "your-email@example.com", // 改成小鱼的邮箱
    subject: "🆕 New Pantry Submission - " + pantryName,
    body: "A new food pantry has been submitted for review:\n\n" +
          "Name: " + pantryName + "\n" +
          "Suburb: " + suburb + "\n\n" +
          "Please review it in the 'Pending Review' sheet:\n" +
          "https://docs.google.com/spreadsheets/d/YOUR_SHEET_ID/edit#gid=PENDING_REVIEW_GID"
  });
}
```

3. 点击 **Triggers**（时钟图标）
4. 添加Trigger:
   - Choose which function to run: `onFormSubmit`
   - Select event source: `From spreadsheet`
   - Select event type: `On form submit`
5. 保存

---

## 🔄 第九步：审核和发布流程

### 日常审核流程

1. **收到新提交**
   - Google Form → 自动进入 `Pending Review`
   - 邮件提醒（如果设置了Apps Script）

2. **审核步骤**
   - 检查Source URL是否有效
   - Google该pantry名称验证存在
   - 检查地址是否准确（Google Maps）
   - 确认开放时间

3. **批准流程**
   - 在 `Pending Review` 表，修改 `Approval Status` 为 `Approved`
   - 复制该行数据
   - 粘贴到 `Live Pantries` 表
   - 填写 `Verified Date` 和 `Verified By`
   - 设置 `Status` 为 `Active`

4. **拒绝流程**
   - 修改 `Approval Status` 为 `Rejected`
   - 在 `Review Notes` 写明原因
   - （可选）回复提交者邮箱说明原因

---

## 🌐 第十步：导出数据给网站使用

### 方法1: Google Sheets API（推荐）

**优势**：实时同步，自动更新

在Next.js项目中：
```javascript
// lib/googleSheets.js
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
    range: 'Live Pantries!A2:R', // 从第2行开始（跳过header）
  });

  const rows = response.data.values;

  return rows.map(row => ({
    id: row[0],
    state: row[1],
    suburb: row[2],
    name: row[3],
    address: row[4],
    postcode: row[5],
    type: row[6],
    hours: row[7],
    phone: row[8],
    email: row[9],
    website: row[10],
    sourceUrl: row[11],
    verifiedDate: row[12],
    status: row[14],
    notes: row[15],
    latitude: parseFloat(row[16]) || null,
    longitude: parseFloat(row[17]) || null,
  }));
}
```

### 方法2: 导出CSV（简单方式）

1. 在Google Sheet，点击 **File** → **Download** → **CSV**
2. 保存为 `food-pantries.csv`
3. 放到Next.js项目的 `public/data/` 文件夹
4. 每次更新数据后重新下载导出

---

## 📊 数据质量维护

### 每月检查清单

- [ ] 检查所有 `Status = Active` 的pantry
- [ ] 验证开放时间是否仍然准确
- [ ] 检查网站链接是否还有效
- [ ] 更新 `Verified Date`
- [ ] 将关闭的pantry移到 `Archive`

### 质量指标

- **覆盖率**: 目标每个LGA至少1个pantry
- **验证频率**: 每个pantry至少每6个月验证一次
- **准确率**: 社区反馈错误率 < 5%

---

## 🎉 完成！

现在你有了一个完整的社区驱动的Food Pantry数据库系统！

**下一步**：
1. ✅ 导入24个现有Melbourne东区pantry数据
2. ✅ 分享Google Form链接给社区
3. ✅ 在awesome-freebies网站添加"Submit a Pantry"按钮
4. ✅ 定期审核和更新数据

---

**📧 联系**: 如有问题，访问 [GitHub Issues](https://github.com/feiyu23/awesome-freebies/issues)

🦊 Generated with Sisi - Your AI Data Fox
