วิธีนำเว็บไซต์ขึ้นโดเมนของคุณ (เพื่อให้ Google และ AI ค้นหาเจอ)

1) อัปโหลดไฟล์ทั้ง 4 ไฟล์ (index.html, robots.txt, sitemap.xml, llms.txt) ไว้ที่ราก (root) ของโดเมน
   เช่น Netlify, Vercel, GitHub Pages, Cloudflare Pages หรือโฮสติ้งทั่วไป
2) แทนที่ "https://YOUR-DOMAIN.com" ใน robots.txt, sitemap.xml และ llms.txt ด้วยโดเมนจริงของคุณ
3) เพิ่มบรรทัดนี้ใน <head> ของ index.html (แทนโดเมนจริง):
   <link rel="canonical" href="https://YOUR-DOMAIN.com/">
   <meta property="og:url" content="https://YOUR-DOMAIN.com/">
4) ส่ง sitemap ที่ Google Search Console และ Bing Webmaster Tools
5) ใส่ลิงก์เว็บไซต์ในโปรไฟล์ LinkedIn, Medium และ FutureSkill เพื่อให้ค้นหาเจอเร็วขึ้น
