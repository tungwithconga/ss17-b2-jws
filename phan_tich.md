Trong đoạn code bạn đưa, vấn đề nằm ở chỗ gọi:

java
if (StringUtils.hasText(jwt) && tokenProvider.validateToken(jwt, null)) {
...
}
Theo thiết kế của JwtTokenProvider (như trong tài liệu Lesson 3), phương thức validateToken thường yêu cầu cả JWT và UserDetails để kiểm tra:

Token có hợp lệ về chữ ký, thời hạn không?

Username trong token có khớp với userDetails.getUsername() không?

Việc truyền null vào validateToken khiến đoạn kiểm tra username.equals(userDetails.getUsername()) không thể thực hiện. Kết quả là validateToken trả về false hoặc ném ngoại lệ → filter không bao giờ thiết lập Authentication vào SecurityContextHolder.