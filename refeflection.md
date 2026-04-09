# Reflection - VinFast Agent Copilot

## Role

Trong dự án này, mình đảm nhận vai trò **Technical PM kiêm AI Agent MVP Developer**. Nếu các tài liệu như `spec-final.md` và `demo-slides.pdf` là phần "ý tưởng và câu chuyện", thì phần việc của mình là biến những ý tưởng đó thành một prototype chạy được thật, có luồng tương tác rõ ràng và đủ thuyết phục để demo. Mình đứng ở vị trí kết nối giữa tư duy sản phẩm và triển khai kỹ thuật: hiểu bài toán của người dùng, đọc lại các failure modes của nhóm, rồi chuyển chúng thành logic trong hệ thống.

## Đóng góp

- Xây dựng ứng dụng `Streamlit` trong `app.py` để tạo giao diện chat cho VinFast Agent Copilot.
- Tích hợp `OpenAI API` với mô hình `gpt-4o-mini`, kết hợp `system prompt`, `session history` và dữ liệu RAG để đảm bảo câu trả lời có định hướng rõ ràng.
- Thiết kế và hiện thực hai agent tools quan trọng là `book_service` và `escalate_to_human`, giúp prototype không chỉ trả lời mà còn biết hành động khi đủ điều kiện hoặc khi gặp tình huống an toàn khẩn cấp.
- Xây dựng logic `retrieve_context()` trong `vinfast_kb.py` theo hướng **Weighted Scoring + Intent Mapping**, để xử lý tốt hơn các cách hỏi tự nhiên bằng tiếng Việt như giá xe, quãng đường di chuyển, bảo hành, sạc pin, showroom và chính sách.
- Chuẩn hóa knowledge base nội bộ trong `data.json`, với dữ liệu bao phủ nhiều nhóm chủ đề như mua xe, sạc, bảo hành, an toàn, chính sách và hỗ trợ khách hàng.
- Phát triển `data_crawler.py` để tự động thu thập, lọc, gắn thẻ và chuẩn hóa dữ liệu từ hệ sinh thái VinFast, tạo nền tảng để KB có thể mở rộng thay vì phụ thuộc hoàn toàn vào nhập tay.
- Tổng hợp lại phần mô tả MVP trong `prototype-readme.md`, giúp sản phẩm có một câu chuyện kỹ thuật rõ ràng: đây không phải chatbot trả lời chung chung, mà là một AI Agent có grounding, có tool calling và có safety fallback.

## Reflection cá nhân

Điều mình học được lớn nhất từ dự án này là: làm AI product không chỉ là gọi model và đợi câu trả lời hay. Phần khó hơn nằm ở việc đặt ranh giới cho AI, quyết định khi nào AI nên trả lời, khi nào AI nên hỏi lại, và khi nào AI phải dừng để chuyển cho con người. Khi đọc lại `spec-final.md` và đối chiếu với code, mình thấy rõ giá trị của việc nghĩ về **trust, failure modes và recall cho safety** ngay từ đầu. Những thứ đó khiến prototype có cảm giác "đúng chất sản phẩm" hơn là một bản demo kỹ thuật đơn thuần.

Mình cũng nhận ra rằng phần mạnh nhất của bản MVP là khả năng nối liền nhiều lớp công việc thành một flow hoàn chỉnh: từ dữ liệu thô, đến RAG, đến suy luận của model, rồi đến hành động cụ thể trên giao diện. Việc hiện thực hóa được flow đặt lịch và flow cảnh báo an toàn khiến mình cảm thấy dự án có tính ứng dụng thực tế hơn hẳn. Nó chứng minh rằng ngay cả với phạm vi hackathon, nếu thiết kế luồng đủ rõ thì AI có thể đóng vai trò như một copilot đáng tin cậy chứ không chỉ là công cụ trả lời câu hỏi.

Tuy vậy, mình cũng thấy sản phẩm vẫn còn nhiều điểm có thể làm tốt hơn. Cơ chế retrieval hiện tại vẫn là heuristic scoring nên chưa thật sự mạnh ở các câu hỏi phức tạp hoặc đa ý. Dữ liệu trong `data.json` cần được cập nhật thường xuyên hơn để tránh rủi ro thông tin cũ. Ngoài ra, nếu đi tiếp sau hackathon, mình muốn bổ sung logging, evaluation pipeline, test cases cho safety intents và một lớp dữ liệu có cấu trúc hơn để giảm phụ thuộc vào prompt. Nói cách khác, mình xem phiên bản hiện tại là một nền móng tốt: chưa hoàn hảo, nhưng đủ chắc để tiếp tục phát triển thành một sản phẩm thực tế hơn.

Nhìn lại toàn bộ quá trình, mình tự hào nhất không phải ở chỗ đã viết được bao nhiêu dòng code, mà ở việc đã góp phần biến một ý tưởng trên slide thành một trải nghiệm có thể chạy, có thể demo, và có thể khiến người khác hình dung ra tương lai của một trợ lý AI cho ngành xe điện. Đó là trải nghiệm giúp mình hiểu rõ hơn vai trò của mình: không chỉ là người code, mà là người chịu trách nhiệm đưa ý tưởng tiến gần hơn tới sản phẩm.
