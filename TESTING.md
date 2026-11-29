# การทดสอบเว็บไซต์ (29 พ.ย. 2569)

| การทดสอบ | เครื่องมือ | ผล |
|---|---|---|
| Lighthouse มือถือ | Google Lighthouse 12 | Performance 93 · Accessibility 95 · Best Practices 96 · SEO 100 |
| Lighthouse คอมพิวเตอร์ | Google Lighthouse 12 (desktop) | Performance 100 · LCP 0.5 s |
| Load test | autocannon · 100 การเชื่อมต่อ · 15 วินาที | 6,812 คำขอ · median 0.23 s · error 0% |
| Stress test | autocannon · 1,000 / 5,000 / 10,000 การเชื่อมต่อ | error 0% · timeout 0 · ไม่ล่ม (เครื่องทดสอบ 2 CPU) |
| Security scan | สคริปต์ตรวจอัตโนมัติแนว OWASP 13 รายการ | ผ่าน 13/13 |

หมายเหตุ
- Load/Stress test รันกับไฟล์ชุดเดียวกับที่ขึ้นจริง บนเครื่องทดสอบ ไม่ได้ยิงไปที่ aobklab.com โดยตรง เว็บจริงให้บริการผ่าน CDN ของ GitHub Pages
- Security scan เป็นการตรวจอัตโนมัติ ไม่ใช่ Penetration test เต็มรูปแบบโดยผู้ทดสอบ

## ทดสอบกับเว็บจริงเอง (k6)
```bash
# ติดตั้ง k6 แล้วรัน: ผู้ใช้เสมือน 200 คน 1 นาที
k6 run - <<'K6'
import http from 'k6/http'; import { check } from 'k6';
export const options = { vus: 200, duration: '1m' };
export default function () { const r = http.get('https://aobklab.com/'); check(r, { '200': (x) => x.status === 200 }); }
K6
```
ทดสอบเฉพาะเว็บของตัวเองเท่านั้น และไม่ควรยิงหนักเกินไปจนผิดเงื่อนไขการใช้งานของ GitHub Pages
