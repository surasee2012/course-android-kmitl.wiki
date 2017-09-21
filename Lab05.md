สิ่งที่ได้เรียนรู้
- Fragment คือ สิ่งที่เข้ามาช่วยนการ reuse Viewgroup ต่าง ๆ ในหน้าจอ ให้สามารถนำกลับมาใช้ใหม่ได้ง่ายขึ้น
- การสร้าง Fragment มี 2 แบบ คือ
    - Declaratively – Fragments สามารถประกาศไว้ใน .xml files โดยใช้ tag <Fragment>
    - Programmatically – Fragments สามารถประกาศเป็น instance ได้โดยการใช้ FragmentManager
- Fragment มี 2 แบบ คือ
    - Replace คือ เมื่อสร้างตัวใหม่ จะลบตัวเก่าทิ้ง ไม่มีการเก็บประวัติของ Fragment
    - Backstact คือ เมื่อสร้างตัวใหม่ จะเอามาซ้อนทับตัวเก่า เมื่อกด Back จะเป็นการลบตัวปัจจุบันแล้วย้อนกลับไปหาตัวก่อนหน้า
- ตัวอย่างคำสั่งในการใช้งาน Fragment

    `FragmentManager fragmentManager = getSupportFragmentManager();`

    `fragmentManager.beginTransaction().add(R.id.fragmentContainer, new DotViewFragment().newInstance()).commit();`