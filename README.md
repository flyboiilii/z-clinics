# Z Clinics — unofficial website preview

A bilingual preview site (English at `/`, Arabic at `/ar`) for Z Clinics / عيادات ز, Ar Rabi, Riyadh. Made for the clinic's review. Not the clinic's official site, not indexed.

Static HTML and one stylesheet. No build step: the repository root is the site.

## Facts on the site, and where each came from

Everything was read off the clinic's public Google listing on 17 December 2026, or is quoted from a public review.

| On the page | Value used | Source |
| --- | --- | --- |
| Trading name | Z Clinics / عيادات ز | Google listing title |
| Category | Dental clinic | Google listing category |
| Address | King Abdulaziz Road, Ar Rabi, Riyadh 13316, Saudi Arabia (طريق الملك عبدالعزيز، الربيع، الرياض 13316) | Google listing address field |
| Hours | Saturday 12:00 PM – 7:00 PM; Sunday to Wednesday 3:00 PM – 9:00 PM; Thursday 12:00 PM – 7:00 PM; Friday closed | Google listing hours panel, expanded and read on 17 December 2026 |
| Phone / WhatsApp | +966 53 531 5324 | Google listing; `wa.me/966535315324` resolves to the WhatsApp Business profile "Z Clinics - عيادات ز" (checked 15 December 2026) |
| Instagram | instagram.com/z.clinics | Google listing website field |
| Dentists named | Dr. Sultanah Al-Zain, Dr. Lulia Al-Zain, Dr. Farah | Named by patients in public Google reviews: سلطانه الزين (cleaning), لوليا الزين (a child's extraction), فرح (a general visit). No roster is published, so the page carries a line that a name comes off it if that dentist leaves |
| Patient quote | One review, reproduced as written, with an English translation on the English route | Public Google review by "M A", two months old when read on 17 December 2026 |
| Map | Google Maps embed for the clinic's address, plus a link to the clinic's own listing | Google listing place ID `0x3e2ee39a7fdeb6b7:0x311d343200f01243` |

## Photography

The five photographs are the clinic's own, from its public Google listing: the lit sign over the entrance, the reception desk with the clinic's mark on the wall, a treatment room, the corridor, and the building from the street at night. Each band is captioned as coming from that listing. No stock photography is used.

## Deliberately left out

- The Google rating and review count, any count of anything, and any description of how the listing was read.
- Prices, treatments and a doctor roster as clinic claims: the listing publishes none, and the page makes no claim about what the clinic does not publish.
- Before/after illustrations, 3D treatment explainers and the shared template sections used by the other previews in this set.

## Structure

The page is built as an appointment card: the clinic's own sign, a card that opens on the three dentists by name, and the week on a stub beside it. Then inside the clinic, the message to send, one patient's review, and finding it.

## Deploy

GitHub Pages serves the repository root; `.nojekyll` keeps the folders as they are. Base path is `/z-clinics/`.
