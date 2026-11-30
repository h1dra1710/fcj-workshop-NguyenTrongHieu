# Personal Information Update Design

## Goal

Complete the missing personal and internship information on the report landing page in both English and Vietnamese.

## Scope

Update only these report content files:

- `content/_index.md`
- `content/_index.vi.md`

Do not modify the existing Project F role, navigation, portrait, or unrelated report sections.

## Content Mapping

| English field | English value | Vietnamese field | Vietnamese value |
| --- | --- | --- | --- |
| Phone Number | 0388009404 | Số điện thoại | 0388009404 |
| Email | tronghieu171026@gmail.com | Email | tronghieu171026@gmail.com |
| University | FPT University Ho Chi Minh City | Trường | Đại học FPT Thành phố Hồ Chí Minh |
| Major | Software Engineering | Ngành | Kỹ thuật phần mềm |
| Class/FCAJ Cohort | FCAJ-FPT-Season 4 | Lớp/khóa FCAJ | FCAJ-FPT-Season 4 |
| Internship Position | Workforce Bootcamp - First Cloud AI Journey | Vị trí thực tập | Workforce Bootcamp - First Cloud AI Journey |
| Internship Company | Amazon Web Services Viet Nam Company Limited | Công ty thực tập | Công ty TNHH Amazon Web Services Việt Nam |
| Internship Duration | 14/09/2026 - 14/12/2026 | Thời gian thực tập | 14/09/2026 - 14/12/2026 |

## Editing Approach

Replace the current placeholder values. Rename the existing `Internship Program` / `Chương trình thực tập` field to the approved position label, then add the company field directly beneath it. Preserve the existing Markdown and spacing style.

## Verification

- Confirm both language files contain every approved value.
- Confirm the personal-information placeholders are removed from both landing pages.
- Build the Hugo site and confirm the build succeeds.
- Review the final diff to ensure no unrelated content changed.
