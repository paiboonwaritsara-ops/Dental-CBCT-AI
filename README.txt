Dental CBCT AI Cloud v0.1.0

1. เปิด index.html ใน Chrome/Edge/Safari ที่รองรับ File API
2. กดเลือกไฟล์ .dcm ที่เก็บในอุปกรณ์
3. เลื่อนแถบภาพ Axial/Coronal/Sagittal และแตะภาพเพื่อเปลี่ยนตำแหน่งตัด
4. ปรับ Window Center / Width ได้

ความเป็นส่วนตัว: โปรแกรมนี้ไม่มีการอัปโหลดไฟล์ DICOM หรือข้อมูลผู้ป่วยออกจากอุปกรณ์
ข้อจำกัด: รองรับเฉพาะ DICOM Part 10, Explicit VR Little Endian, 16-bit monochrome, uncompressed multi-frame; ยังไม่มี AI, 3D, ระบบเซิร์ฟเวอร์ หรือเครื่องมือวัดระยะที่ผ่านการสอบเทียบ
หมายเหตุ: การแสดงภาพ coronal/sagittal อาศัยการเรียงเฟรมตามลำดับที่เก็บในไฟล์ ยังไม่ตรวจสอบ orientation/spacing ในทุกแกนตามมาตรฐานทางคลินิก
การทดสอบ: ต้องให้ผู้ใช้ทดลองบนอุปกรณ์จริงก่อนยืนยันว่าผ่าน
