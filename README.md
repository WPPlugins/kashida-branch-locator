# <img src="assets/screens/icon.png" alt="Kashida Branch Locator icon" width="64" align="left"> Kashida Branch Locator

**Current release:** `2.7.0`

<p align="center">
  <img src="assets/screens/banner.png" alt="Kashida Branch Locator — Find and showcase every location" width="100%">
</p>

<p align="center">
  <strong>Find and showcase every location.</strong><br>
  Manage company branches, offices, stores, service centers, and other locations, then display them on your WordPress website using flexible, customizable layouts.
</p>

<p align="center">
  <a href="https://kashida.ly/wp-plugins/kashida-branch-locator/"><strong>View Plugin on Kashida</strong></a>
  &nbsp; • &nbsp;
  <a href="https://github.com/mrwan-bg/kashida-branch-locator/archive/refs/heads/main.zip"><strong>Download from GitHub</strong></a>
</p>

<p align="center">
  <strong>Interactive maps · Live search · City and group filters · CSV/XLSX import · RTL support</strong>
</p>

## Features

- **Multiple display layouts:** Table, Cards, List, Accordion, Map, and Map + Table.
- **Interactive map:** Display branch markers with OpenStreetMap tiles; selecting a marker and selecting a branch row stay synchronized.
- **Live search and filters:** Let visitors search by keyword and filter by city or group.
- **Sortable results:** Sort supported table columns and browse results with pagination or configured infinite scrolling.
- **Branch groups:** Organize locations into groups and assign custom group colors.
- **CSV and XLSX import:** Import branch records with a preview and optional updates to existing branches.
- **Flexible contact actions:** Display phone links and a Call button, plus a user-initiated Google Maps Directions link.
- **Responsive and multilingual-ready:** RTL/LTR-aware output, including Arabic interfaces, with typography inherited from the active theme.
- **Refined visual system:** Softer borders, clearer text contrast, consistent group text colors, compact mobile branch cards, and improved spacing across all layouts.
- **Improved visitor controls:** Consistent search and filter control heights, neutral Search button styling, and compact result-count labels.
- **Improved Display Builder and admin UI:** Clearer builder layout and previews, better-organized settings, and refined admin controls.
- **Display Builder:** Configure the layout, fields, search, filters, sorting, pagination, map options, and actions, then generate a shortcode.
- **Privacy-conscious operation:** No analytics, advertising, telemetry, licensing checks, or developer-server tracking.

## Screenshots

### Display Builder

<p align="center">
  <img src="assets/screens/screenshot-1.png" alt="Display Builder with layout choices, branch list, interactive map, and shortcode generator" width="100%">
</p>

### Search, filters, and sorting

<p align="center">
  <img src="assets/screens/screenshot-2.png" alt="Branch listing with live search, city and group filters, and sortable columns" width="100%">
</p>

### Synchronized table and map

<p align="center">
  <img src="assets/screens/screenshot-3.png" alt="Selecting a branch row highlights its location on the interactive map" width="100%">
</p>

### Multiple frontend layouts

<p align="center">
  <img src="assets/screens/screenshot-4.png" alt="Examples of Table, Cards, List, Accordion, Map, and Map plus Table layouts" width="100%">
</p>

## Quick start

1. Install and activate **Kashida Branch Locator** from the WordPress dashboard, or upload the plugin folder to `/wp-content/plugins/`.
2. Open **Kashida Branch Locator** in the WordPress dashboard.
3. Add branch groups and branch locations, or import records from CSV/XLSX.
4. Use the Display Builder to configure your preferred presentation and copy its generated shortcode.
5. Add the shortcode to the page where you want the branch locator to appear.

## Shortcodes

Display all branches using the default layout:

```text
[kashida_branch_locator]
```

Choose a layout:

```text
[kashida_branch_locator layout="table"]
[kashida_branch_locator layout="cards"]
[kashida_branch_locator layout="list"]
[kashida_branch_locator layout="accordion"]
[kashida_branch_locator layout="map"]
[kashida_branch_locator layout="map-table" search="true" pagination="true"]
```

Display specific locations or groups:

```text
[kashida_branch_locator city="Tripoli"]
[kashida_branch_locator group="grp_xxxxxxxx"]
[kashida_branch_locator branch="br_xxxxxxxx"]
[kashida_branch_locator groups="grp_xxxxxxxx,grp_yyyyyyyy" layout="cards"]
[kashida_branch_locator branches="br_xxxxxxxx,br_yyyyyyyy" layout="map-table"]
```

Display a map for one group:

```text
[kashida_branch_group_map group="grp_xxxxxxxx" zoom="6" height="600"]
```

Replace example IDs with the actual branch or group IDs from your site.

## Importing branch data

CSV and XLSX files are supported directly. The import template should include these columns:

- `Name`
- `City`
- `Address`
- `Phone`
- `Lat`
- `Lng`
- `Group`

Latitude and longitude can be provided in separate `Lat` and `Lng` columns. The legacy `Location` value in `latitude,longitude` format is also supported. The maximum accepted upload size is 10 MB. Legacy `.xls` files require PhpSpreadsheet on the server; CSV or XLSX is recommended.

## Requirements

- WordPress 5.8 or later
- PHP 8.0 or later

## Maps and external services

- **OpenStreetMap:** Map tiles are requested by the visitor's browser when a map is displayed. See the [OpenStreetMap website](https://www.openstreetmap.org/), [tile usage policy](https://operations.osmfoundation.org/policies/tiles/), and [privacy policy](https://osmfoundation.org/wiki/Privacy_Policy).
- **Google Maps:** The Directions action opens Google Maps only when a visitor chooses it. See the [Google privacy policy](https://policies.google.com/privacy).

The plugin itself does not include analytics, advertising, telemetry, licensing checks, or automatic tracking, and does not contact the developer's servers for plugin operation.

## Documentation and links

- **Website:** [Kashida Media Services](https://kashida.ly/)
- **Plugin page:** [Kashida Branch Locator on Kashida.ly](https://kashida.ly/wp-plugins/kashida-branch-locator/)
- **WordPress plugin directory:** [Kashida Branch Locator](https://wordpress.org/plugins/kashida-branch-locator/)
- **WordPress readme:** [readme.txt](readme.txt)
- **License:** [GPL-2.0-or-later](https://www.gnu.org/licenses/gpl-2.0.html)

---

Designed and developed by **Kashida Media Services**.


## Compatibility

- Tested successfully with WordPress 7.2.
- Tested successfully with PHP 8.6.
- Minimum requirements remain WordPress 5.8 and PHP 8.0.

---

## شرح الإضافة بالعربية

**إضافة مواقع الفروع من كشيدة (Kashida Branch Locator)** تساعدك على إدارة فروع شركتك ومكاتبها ومتاجرها ومراكز خدماتها من لوحة تحكم ووردبريس، ثم عرضها للزوار بطريقة منظمة وسهلة الاستخدام.

يمكنك إضافة الفروع يدوياً أو استيراد بياناتها من ملفات CSV وXLSX، وتنظيمها ضمن مجموعات مع تخصيص لون لكل مجموعة. كما تتيح الإضافة للزوار البحث عن الفروع وتصفيتها حسب المدينة أو المجموعة، والوصول إلى بيانات الاتصال والاتجاهات.

### طرق عرض الفروع

توفر الإضافة ستة أنماط للعرض، ويمكن اختيار النمط المناسب من أداة إعداد العرض (Display Builder):

- **الجدول (Table):** عرض بيانات الفروع في جدول منظم.
- **البطاقات (Cards):** عرض كل فرع داخل بطاقة مستقلة.
- **القائمة (List):** عرض الفروع في قائمة رأسية.
- **الأكورديون (Accordion):** تنظيم الفروع في أقسام قابلة للفتح والإغلاق.
- **الخريطة (Map):** عرض مواقع الفروع على خريطة تفاعلية.
- **الخريطة والجدول (Map + Table):** الجمع بين الخريطة وقائمة الفروع مع مزامنة التحديد بينهما.

### أبرز الإمكانات

- إدارة الفروع ومجموعاتها من لوحة تحكم ووردبريس.
- البحث المباشر والتصفية حسب المدينة أو المجموعة.
- ترتيب النتائج وتقسيمها إلى صفحات، مع دعم التحميل اللانهائي عند تفعيله.
- استيراد بيانات الفروع من CSV وXLSX مع معاينة البيانات قبل الاستيراد.
- عرض أرقام الهاتف وروابط الاتصال والاتجاهات إلى الفرع.
- دعم اتجاهي الكتابة من اليمين إلى اليسار (RTL) ومن اليسار إلى اليمين (LTR).
- إعداد شكل العرض والحقول وأدوات البحث والتصفية من خلال Display Builder، ثم نسخ الرمز القصير وإضافته إلى أي صفحة.
- استخدام خرائط OpenStreetMap دون الحاجة إلى مفتاح API من Google Maps.

### طريقة الاستخدام باختصار

1. ثبّت الإضافة وفعّلها من لوحة تحكم ووردبريس.
2. أضف مجموعات الفروع، ثم أضف الفروع أو استوردها من ملف CSV أو XLSX.
3. افتح أداة **Display Builder** واختر طريقة العرض والحقول وخيارات البحث والتصفية.
4. انسخ الرمز القصير الذي تنشئه الأداة، وأضفه إلى الصفحة التي تريد عرض الفروع فيها.

الإضافة لا تفرض نوع خط على الواجهة الأمامية، بل ترث الخط واتجاه النص من القالب النشط. كما أنها لا تتضمن أدوات تحليل أو إعلانات أو تتبع للزوار.
