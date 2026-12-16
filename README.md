# Thiết kế mạng doanh nghiệp và giám sát hiệu năng bằng Zabbix

## Tổng quan dự án

Dự án mô phỏng thiết kế hệ thống mạng cho mô hình siêu thị gồm 3 tầng, sử dụng kiến trúc Core – Distribution – Access. Hệ thống kết hợp tường lửa FortiGate để kiểm soát lưu lượng và Zabbix để giám sát hoạt động mạng.

Đây là dự án nhóm được triển khai trong môi trường mô phỏng EVE-NG.

## Sơ đồ và phân chia mạng

Mạng được chia thành các VLAN theo chức năng:

| VLAN | Chức năng | Dải địa chỉ IP |
|---|---|---|
| 10 | POS | 10.10.10.0/24 |
| 20 | OFFICE | 10.10.20.0/24 |
| 30 | SERVER | 10.10.30.0/24 |
| 40 | CCTV | 10.10.40.0/24 |
| 50 | STAFF | 10.10.50.0/24 |
| 60 | GUEST | 10.10.60.0/24 |
| 70 | WAREHOUSE | 10.10.70.0/24 |
| 99 | MANAGEMENT | 10.10.99.0/24 |

![Sơ đồ thiết kế mạng](assets/network-topology.webp)

## Công nghệ sử dụng

- **EVE-NG:** Mô phỏng và kiểm thử hệ thống mạng.
- **Fortinet FortiGate:** Tường lửa, chính sách truy cập và NAT.
- **Zabbix:** Giám sát thiết bị và lưu lượng mạng thông qua SNMP.
- **VLAN, 802.1Q, STP:** Phân chia mạng, cấu hình trunk và hỗ trợ dự phòng.
- **Định tuyến:** Kết nối giữa các mạng và ra Internet.

## Nội dung triển khai

- Xây dựng mô hình mạng theo kiến trúc Core – Distribution – Access.
- Cấu hình VLAN, địa chỉ IP và định tuyến giữa các mạng.
- Thiết lập kết nối dự phòng và kiểm tra STP.
- Cấu hình FortiGate, chính sách tường lửa và NAT.
- Tích hợp Zabbix qua SNMP để theo dõi trạng thái thiết bị và lưu lượng mạng.

## Kiểm thử và kết quả

Kiểm tra kết nối giữa các VLAN, kết nối đến máy chủ và truy cập Internet thông qua FortiGate. Đồng thời, kiểm tra khả năng giám sát thiết bị trên Zabbix và hoạt động dự phòng đường truyền trong môi trường mô phỏng.

## Báo cáo

Báo cáo chi tiết của dự án được đính kèm trong repository dưới dạng PDF.


