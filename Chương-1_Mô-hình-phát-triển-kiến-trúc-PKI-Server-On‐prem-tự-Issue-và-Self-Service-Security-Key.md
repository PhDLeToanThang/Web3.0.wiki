Thông qua ví dụ về mô hình kích hoạt, cấu hình và triển khai TOTP cho Điện toán Đường Biên hoặc IoT gateway hoặc Điện toán Computing nói chung:

```mermaid
graph TD
    0[0. Firewall Gateway]
	0 --> G[A. Thông qua Haproxy/Firewall Gateway]
	G --> A[1. Cài đặt máy ảo Ubuntu 22.04 LTS] --> B[2. Cấu hình network netplan ens192]
    B --> C[3. Truy cập trang wget guacamole/main/advanced/1-setup.sh]
    C --> D[4. Cài đặt và cấu hình gói phần mềm]
    D --> H[4a. Chọn Nginx Proxy]
    H --> I[4b. Tự phát hành và ký chứng chỉ cho DNS hosts local]
	I --> E[5. Cấu hình Guacamole]
	E --> F[6.1. Kích hoạt TOTP bằng MS Authenticator]
	E --> M[6.2 Kích hoạt TOTP bằng Google/Citrix Authenticator]
	E --> N[6.3 Kích hoạt TOTP/HOTP/ Fido2/HW token customizer]
	
    H --> J[4c. Chọn Let's Encrypt với DNS công khai]
	J --> K[5. Cấu hình Guacamole]
    K --> L[6.1 Kích hoạt TOTP bằng MS Authenticator]
    K --> M[6.2 Kích hoạt TOTP bằng Google/Citrix Authenticator]
    K --> N[6.3 Kích hoạt TOTP/HOTP/ Fido2/HW token customizer]

    style A fill:#FFD700, stroke:#333, stroke-width:2px
    style B fill:#FFD700, stroke:#333, stroke-width:2px
    style C fill:#FFD700, stroke:#333, stroke-width:2px
    style D fill:#FFD700, stroke:#333, stroke-width:2px
    style E fill:#FFD700, stroke:#333, stroke-width:2px
    style F fill:#FFD700, stroke:#333, stroke-width:2px
    style G fill:#FFD700, stroke:#333, stroke-width:2px
    style H fill:#FFD700, stroke:#333, stroke-width:2px
    style I fill:#FFD700, stroke:#333, stroke-width:2px
    style J fill:#FFD700, stroke:#333, stroke-width:2px
	style K fill:#FFD700, stroke:#333, stroke-width:2px
	style L fill:#FFD700, stroke:#333, stroke-width:2px
	style M fill:#FFD700, stroke:#333, stroke-width:2px
	style N fill:#FFD700, stroke:#333, stroke-width:2px
	
```

Hoặc sẽ có bản thiết kế chuyên sâu hơn:

![Training_Diagram_from_AI-Page-4](https://github.com/PhDLeToanThang/guacamole/assets/106635733/1bca2e7d-6428-4daf-a65f-70b72cac918b)

Chúng ta sẽ thấy nhu cầu cần có Public Key Infrastructure trong hạ tầng của Doanh nghiệp ngày nay là vô cùng quan trọng, thiết yếu hơn bao giờ hết.
1. Chúng không còn là cách thuần túy có nhu cầu mua chữ ký số của hãng thứ 3 cho Web API, Email Server, UCs ... mà là cho DevSecOps đội Dev APIs.
1. Chúng cũng không còn là nhu cầu mua/ thuê Security Key hardware OTP của một hãng thứ 3 khi mà Người làm việc có hơn 3000 APIs cần Digital Signature Security.
1. Chúng cần tự issue cấp phát quản lý theo quy trình bảo mật nội bộ về việc dùng USB Security Key của Chính QA, kiểm định , kiểm toán CNTT nội bộ kiểm soát trong IT của Doanh nghiệp, vừa để tránh xung đột với rất nhiều quy định chính xách thay đổi về được/không được phép dùng USB Controller khác nhau.


