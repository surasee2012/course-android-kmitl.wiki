สิ่งที่ได้เรียนรู้
    - Intent เป็นคำสั่งเปิดจากหน้าหนึ่งไปอีกหน้าหนึ่ง หรือจากแอปพลิเคชันหนึ่งไปอีกแอปพลิเคชันหนึ่ง ได้แก่
        - Explicit Intent เป็น Intent ที่ส่งค่าภายในแอปพลิเคชันเดียวกัน โดยจะส่งที่ละค่าคือ ส่ง key และ value เมื่อจะเรียกใช้ ก็เรียกจาก key
        - Implicit Intent เป็น Intent ที่ส่งค่าระหว่างแอปพลิเคชัน
    - Serializable เป็นการส่งค่าโดยการ copy Object ก่อนแล้วค่อยส่ง โดยส่งเป็น key และ value ออกแบบมาสำหรับภาษา Java
    - Parcelable เป็นการส่งค่าโดยการส่ง Object ทั้งก้อน ออกแบบมาสำหรับการเขียน Android ไวกว่าแบบ Serializable มาก
    - ตัวอย่างคำสั่งการเปลี่ยนหน้า Activity 
        `Intent intent = new Intent(MainActivity.this, SecondActivity.class);
        startActivity(intent);`
    - ในการกลับมายัง Activity เดิมจะไม่ใช้คำสั่ง startActivity(intent); แต่จะใช้คำสั่ง
        `finish();`
    - ตัวอย่างการ Put Extra (การส่งค่าผ่าน Activity)
        `intent.putExtra("xValue", 30);`