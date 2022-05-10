## User Flow
> ผู้ใช้งานหลัก นักศึกษา

![Flow 1 User Flow](https://github.com/Bot-Bank100/SDTE-Final/blob/main/wiki%20image/User%20Flow.png)

***

## Course Page
> หน้าที่ผู้ใช้เข้ามาเพื่อดูหลักสูตรวิชาระดับปริญญาเอก

### ประกอบไปด้วย 
ส่วน Dropdown ค้นหา
* Dropdown ค้นหา 'คณะ'
* Dropdown ค้นหา 'รอบรับสมัคร'
* Dropdown ค้นหา 'โครงการ'
* Dropdown ค้นหาหลักสูตร ไทย / นานาชาติ
* Dropdown คำค้นหาเพิ่มเติมจากคำ

ส่วน แสดงผลการค้นหาในแต่ละเขต
* หลักสูตร
* แผนการศึกษา
* ปีการศึกษา รอบ โครงการ
* หลักสูตร ไทย/อังกฤษ
* วันที่เปิดรับสมัคร
* ปุ่มสมัคร
* ปุ่มประกาศรับสมัคร
* ปุ่มคุณสมบัติผู้สมัคร

***

## Acceptance Test Test-to-Pass
> ตารางการตรวจสอบ

| Case No | Case Name | Case Description | Input | Expected Result | Test Result |
| :-----------: | :-----------: | :-----------: | :-----------: | :-----------: | :-----------: |
| 1 | ไม่ใส่อะไรเลย | ไม่ใส่ Input อะไรเลย | - | แสดงข้อมูลหลักสูตรทุกหลักสูตร | N/A |
| 2 | ค้นหา 'คณะ' อย่างเดียว | ค้นหา 'คณะ' โดยไม่ใส่ข้อมูลอื่น | ชื่อคณะ | แสดงข้อมูลหลักสูตรทุกหลักสูตร | N/A |
| 3 | ค้นหา 'รอบรับสมัคร' อย่างเดียว | ค้นหา 'รอบรับสมัคร' โดยไม่ใส่ข้อมูลอื่น | รอบสมัคร | แสดงข้อมูลหลักสูตรที่ชื่อคณะตรง | N/A |
| 4 | ค้นหา 'โครงการ' อย่างเดียว | ค้นหา 'โครงการ' โดยไม่ใส่ข้อมูลอื่น | ชื่อโครงการ | แสดงข้อมูลหลักสูตรที่รอบสมัครตรง | N/A |
| 5 | ค้นหาหลักสูตรไทย​อย่างเดียว | ค้นหาหลักสูตรไทย​ โดยไม่ใส่ข้อมูลอื่น | ประเภทหลักสูตร | แสดงข้อมูลหลักสูตรที่ประเภทหลักสูตร | N/A |
| 6 | ค้นหาเพิ่มเติมจากคำอย่างเดียว | ค้นหาเพิ่มเติมจากคำ โดยไม่ใส่ข้อมูลอื่น | คำค้นหา | แสดงข้อมูลหลักสูตรที่คำค้นหาตรง | N/A |
| 7 | การแสดงผล | การแสดงผลถูกต้องตามที่ออกแบบ | - | แสดงผลถูกต้องตามที่ออกแบบ | N/A |

***

## Technical
### Front-end
![](https://github.com/Bot-Bank100/SDTE-Final/blob/main/wiki%20image/Front-end.png)
### Back-end 
![](https://github.com/Bot-Bank100/SDTE-Final/blob/main/wiki%20image/Back-end.png)
### Database
![](https://github.com/Bot-Bank100/SDTE-Final/blob/main/wiki%20image/Database.png)

## การสร้างข้อมูลใน MongoDB
ใน Github จะมีไฟล์ข้อมูล json 2 ไฟล์ ชื่อว่า "bangkokCourses" และ "chumphonCourses"  
ใน mongoDB ให้สร้าง Database ชื่อว่า "SDTE" และสร้าง 2 Collections คือ "Courses" และ "ChumphonCourses"  
เพิ่มข้อมูลเข้าไป "bangkokCourses" => "Courses" และ "chumphonCourses" => "ChumphonCourses"  

## Docker Port
### Front-end
9080
### Back-end
3080
### MongoDB
8000
***

## Project Management Tool
> Trello

มีการแบ่งงานออกเป็น 6 ส่วน ได้แก่ Front-end Back-end Database Testing Docker และ Jenkins โดยมีการใส่ Label ไว้ในแต่ละ Task เพื่อบ่งบอกว่าเป็นส่วนไหน  
https://trello.com/invite/b/6anUzqk6/d344b2b499b67ee9bce87d73cacd03ed/stde-final

