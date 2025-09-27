-Truy cập route profile - thất bại - chưa đăng kí
Method: GET
URL: http://localhost:3000/api/auth/profile
Kết quả: "error": "Access denied"
![alt text](<public/images/Screenshot 2025-09-27 181336.png>)

-Truy cập route register - thành công
Method: POST
URL: http://localhost:3000/api/auth/register
Kết quả: "message": "User registered successfully!"
![alt text](<public/images/Screenshot 2025-09-27 181930.png>)
![alt text](<public/images/Screenshot 2025-09-27 182057.png>)

-Truy cập route login - thành công
Method: POST
URL: http://localhost:3000/api/auth/login
Kết quả: "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjY4ZDdjODM0NmRkOTFmNDBkMTFhMzFhMCIsImlhdCI6MTc1ODk3MjE5NywiZXhwIjoxNzU4OTc1Nzk3fQ.Uum_QlGGQOk8raDn0C1OAXYcUR_PhiRS0-k6Mtu3QL4"
![alt text](<public/images/Screenshot 2025-09-27 182328.png>)

-Truy cập route profile -thành công 
Method: GET
URL: http://localhost:3000/api/auth/profile
Kết quả:
    "_id": "68d7c8346dd91f40d11a31a0",
    "username": "My",
    "email": "test@example.com",
    "__v": 0
![alt text](<public/images/Screenshot 2025-09-27 182633.png>)

-Truy cập route profile -không thành công - token hết hạn
Method: GET
URL: http://localhost:3000/api/auth/profile
Kết quả:"error": "Invalid token"
![alt text](<public/images/Screenshot 2025-09-27 192342.png>)
![alt text](<public/images/Screenshot 2025-09-27 192353.png>)