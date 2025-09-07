# Tailscale Exit Node qua Docker Compose (dùng IP mạng nhà trên điện thoại)

> Mục tiêu: Điện thoại/laptop của bạn kết nối VPN về **máy tại nhà** rồi **ra Internet bằng IP mạng nhà** (giống như đang ở nhà), đồng thời truy cập được các thiết bị LAN (NAS, camera, web nội bộ…).

🗂 Cấu trúc khuyến nghị của repo
.
├─ README.md
├─ docker-compose.yml
└─ .env.example

🔐 Tạo Auth Key đúng

Tuyệt đối không dùng API key (tskey-api-...). Bạn cần Auth key dạng tskey-auth-....

Mở https://login.tailscale.com/admin/settings/keys

Generate auth key

(Tuỳ chọn) Reusable nếu muốn dùng lại nhiều lần

(Tuỳ chọn) Ephemeral nếu muốn node tạm thời

Sao chép key tskey-auth-... rồi dán vào file .env

📄 .env.example

Sao chép thành .env rồi thay giá trị cho phù hợp. Không commit .env lên GitHub.

# Bắt buộc: Dùng AUTH KEY, KHÔNG phải API key
TS_AUTHKEY=tskey-auth-REPLACE_ME

# Dải LAN nhà bạn (đổi cho đúng)
LAN_CIDR=192.168.1.0/24

# Tên hiển thị trong Tailscale Admin
TS_HOSTNAME=home-gateway

🐳 docker-compose.yml
version: "3.8"

services:
  tailscale:
    image: tailscale/tailscale:latest
    container_name: tailscale
    hostname: ${TS_HOSTNAME:-home-gateway}
    network_mode: "host"
    cap_add:
      - NET_ADMIN
      - NET_RAW
    devices:
      - /dev/net/tun:/dev/net/tun
    volumes:
      - ./tailscale-state:/var/lib/tailscale
    environment:
      # Phải là tskey-auth-..., không dùng tskey-api-...
      - TS_AUTHKEY=${TS_AUTHKEY}
      # Quảng bá Exit Node và route cho dải LAN
      - TS_EXTRA_ARGS=--advertise-exit-node --advertise-routes=${LAN_CIDR}
      - TS_ACCEPT_DNS=true
    restart: unless-stopped

🚀 Khởi động & cấu hình
1) Chuẩn bị kernel TUN + IP forwarding
# Bật TUN (nếu máy chưa có /dev/net/tun)
sudo modprobe tun
ls -l /dev/net/tun

# Bật IP forward tạm thời (để Exit Node/Subnet hoạt động)
sudo sysctl -w net.ipv4.ip_forward=1
sudo sysctl -w net.ipv6.conf.all.forwarding=1

# (Tuỳ chọn) Thiết lập vĩnh viễn:
# echo "net.ipv4.ip_forward = 1" | sudo tee -a /etc/sysctl.conf
# echo "net.ipv6.conf.all.forwarding = 1" | sudo tee -a /etc/sysctl.conf
# sudo sysctl -p

2) Chạy Docker Compose
docker compose up -d
docker logs -f tailscale


Log không được hiển thị --tun=userspace-networking. Nếu có, kiểm tra lại devices: /dev/net/tun và modprobe tun.

3) Bật Route & Exit Node trong Tailscale Admin

Vào Admin → Machines → home-gateway

Bấm Enable / Approve cho Subnet routes: ${LAN_CIDR}

Bật Use as exit node

4) Kết nối từ điện thoại/laptop

Cài app Tailscale → đăng nhập cùng tài khoản

Chọn Use Exit Node → home-gateway

(Tuỳ chọn) Bật Use Tailscale DNS

🧪 Kiểm tra

Truy cập https://whatismyip.com trên điện thoại → thấy IP mạng nhà.

Ping một thiết bị trong LAN (ví dụ 192.168.1.100).

Truy cập dịch vụ nội bộ (NAS, camera, web server nội bộ…).

🛠️ Troubleshooting
1) Container thoát với lỗi “key cannot be used for node auth”

Bạn đang dùng API key (tskey-api-...). Hãy tạo Auth key (tskey-auth-...) và thay vào .env.

2) Log hiển thị --tun=userspace-networking

Thiếu TUN. Kiểm tra:

Có dòng devices: - /dev/net/tun:/dev/net/tun trong compose.

Chạy sudo modprobe tun.

Dùng network_mode: host.

3) Đã chạy nhưng không thấy route/exit node

Vào Admin và Enable/Approve route LAN_CIDR.

Bật Use as Exit Node cho home-gateway.

4) Vẫn không ra Internet qua IP nhà

Kiểm tra IP forwarding:

sysctl net.ipv4.ip_forward
sysctl net.ipv6.conf.all.forwarding


Tắt VPN khác hoặc firewall cứng đầu trên máy tại nhà.

Thử restart:

docker compose restart tailscale

5) Đổi dải mạng LAN

Sửa LAN_CIDR trong .env, rồi:

docker compose down
docker compose up -d


Vào Admin Enable/Approve lại route mới.

🔒 Bảo mật & lưu ý

Không commit .env có TS_AUTHKEY thật lên GitHub.

Thu hồi key khi mất an toàn: Admin → Settings → Keys.

Bạn đang biến máy tại nhà thành cổng thoát Internet; băng thông & chính sách ISP phụ thuộc tuyến nhà bạn.

Có thể kết hợp với ACLs trong Tailscale để hạn chế quyền thiết bị.

🧹 Gỡ bỏ
docker compose down
# (Tuỳ chọn) Xoá state
sudo rm -rf tailscale-state


Thu hồi Auth key trong Admin → Settings → Keys nếu không dùng nữa.

❓ FAQ

Q: Có cần mở port trên router không?
A: Không cần. Tailscale tự xuyên NAT.

Q: ZeroTier có làm tương tự được không?
A: Có (LAN ảo + exit node), nhưng hướng dẫn này tối ưu cho Tailscale (nền WireGuard, cấu hình đơn giản).

Q: Có dùng Cloudflare Tunnel/Traefik ở đây không?
A: Không cần cho mục tiêu ra Internet bằng IP nhà. Cloudflare/Traefik chỉ hữu ích khi bạn muốn công khai web nội bộ ra Internet qua HTTPS.

Chúc bạn triển khai thuận lợi! Nếu cần mình có thể bổ sung systemd service hoặc hướng dẫn IPv6.
