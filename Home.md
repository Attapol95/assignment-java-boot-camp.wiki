# flow การทำงาน
1. ค้นหาสินค้า converce retunr สินค้า converce กลับมา api path -> /product?productName=Converse
1. กดที่ product box ไปหน้าแสดง product detail api paht -> /product/3
1. กดเพิ่ม product ลงตะกร้าสินค้าหน้าบ้านเก็บ product data ใน localstorage
1. กด ตะกร้าสินค้าดึง product data จาก localstorage มาแสดง
1. กดชำระสินค้าแสดงหน้า shipping ใส่ข้อมูล shipping กดดำเนินการต่อ กรอกข้อมูลการชำระเงิน กดสั่งซื้อสินค้า เมื่อชำระเงินสำเร็จจะ return ข้อมูลการชำระเงินกลับมา api paht -> payment 


# Apis
| Method        | Url                    | Decscription   | Sample Valid Request Body | Sample Valid Response Body                       |
| ------------- | ---------------------- | -------------- | ------------------------- | ------------------------------------------------ |
| Get           | /product?productName=  | search product |                          | <img width="269" alt="image" src="https://user-images.githubusercontent.com/99807945/155889751-d4078e3d-c2a6-490b-80a5-a38e83d4725b.png">|
| Get | /product/{prodcutId} | get product by id | | <img width="616" alt="image" src="https://user-images.githubusercontent.com/99807945/155889867-402ffa68-ea2a-4993-8565-64168e5c8071.png"> |
| Post | /payment | payment | <img width="329" alt="image" src="https://user-images.githubusercontent.com/99807945/155889954-1383fe74-5acf-466b-823b-6493e5201db7.png">| <img width="252" alt="image" src="https://user-images.githubusercontent.com/99807945/155889990-cc17da25-a3a4-41ae-bfe6-932467098b01.png"> |





                                 


