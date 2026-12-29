# Kịch bản thuyết trình: phần thí nghiệm (slide v103)

Mỗi khối là lời dẫn cho một slide, lấy từ speaker notes. Phần **Ghi chú** in nghiêng là để chuẩn bị trả lời câu hỏi, không đọc thành tiếng. Số liệu chi tiết đầy đủ nằm trong speaker notes của file .pptx (mục “— CHI TIẾT —”).

---

## Slide 46 · DEEP VIDEO DISCOVERY · CS529 · NHÓM 5 · “Thí nghiệm và đóng góp của nhóm”

Phần này có năm ý: so DVD với paper, so với hai baseline, xem độ phức tạp của câu hỏi ảnh hưởng thế nào, chỉ ra hạn chế của DVD, rồi trình bày bản cải tiến.

---

## Slide 47 · THÍ NGHIỆM · SO VỚI PAPER · “Thay o3 bằng mô hình mở, DVD đạt 74,2% trên 500 câu”

Mỗi thanh là một kết quả trên LVBench. Xám là số in trong paper, xanh là nhóm tự chạy. Không đọc hai con số 74,2 là "bằng nhau": số câu và điều kiện chạy khác nhau, xem slide sau.

---

## Slide 48 · THÍ NGHIỆM · SO VỚI PAPER · “Điều kiện chạy khác nhau, chỉ nên so tham khảo”

Ba cột khác nhau ở nhiều điểm cùng lúc, nên không quy chênh lệch điểm cho riêng một yếu tố nào.

---

## Slide 49 · THÍ NGHIỆM · SO VỚI PAPER · “Với mô hình mở, agent vẫn hơn quy trình cố định”

Cả paper và nhóm đều thấy cùng một thứ tự: xem trực tiếp thấp nhất, quy trình cố định ở giữa, agent cao nhất. So mức chênh trong từng bên, không so điểm tuyệt đối, vì mỗi bên dùng mô hình và số câu khác nhau. Hai cột 74,2 trùng nhau là ngẫu nhiên.

"Xem trực tiếp" và "quy trình cố định" của nhóm là hai baseline End-to-End và Fixed, giới thiệu kỹ ở slide 55.

---

## Slide 50 · THÍ NGHIỆM · SO VỚI PAPER · “Bỏ Clip Search làm điểm giảm nhiều nhất”

Bỏ lần lượt từng công cụ rồi xem điểm giảm bao nhiêu. Ở cả paper và nhóm, bỏ Clip Search làm điểm giảm nhiều nhất. Global Browse ít ảnh hưởng nhất.

Global Browse ở đây lấy đều caption trên cả video, theo cách paper mô tả.

---

## Slide 51 · THÍ NGHIỆM · SO VỚI PAPER · “Số bước tối đa: 8 và 15 cho điểm gần nhau”

Ngoài công cụ, nhóm thử giới hạn số bước như paper.

Số bước: paper giảm từ 15 xuống 8 bước chỉ mất 1,9 điểm. Nhóm thử trên 60 câu, 8 bước không thấp hơn 15 bước, nhưng mẫu nhỏ nên chưa kết luận được. Accuracy ở đây thấp hơn slide so với paper vì chỉ tính trên 60 câu: cùng cấu hình 15 bước, chỉ caption, đủ 1.549 câu đạt 67,7%. Còn 74,2% là bản khác, có xem ảnh.

---

## Slide 52 · THÍ NGHIỆM · SO VỚI PAPER · “Suy luận là nhóm câu hỏi khó nhất”

Bản xem ảnh chênh paper không quá 2 điểm ở năm nhóm, riêng suy luận thấp hơn 7,3 điểm. Bản chỉ caption thấp hơn paper ở cả sáu nhóm, nhiều nhất ở tóm tắt, suy luận và định vị thời gian. Đây là so tham khảo: mô hình và số câu khác nhau, nhóm tóm tắt chỉ có 18 câu ở bản 500.

---

## Slide 53 · THÍ NGHIỆM · SO VỚI PAPER · “Tìm càng lâu, đúng càng ít”

Mỗi câu hỏi được xếp vào một kiểu theo chuỗi công cụ agent đã gọi. Thứ tự accuracy giữa các kiểu ở hai bên như nhau. Điểm khác: agent của nhóm hay kẹt ở Clip Search hơn, 39,6% so với 27,4%. Câu khó khiến agent tìm lâu hơn, nên không nói tìm lâu làm agent sai.

---

## Slide 54 · THÍ NGHIỆM · SO VỚI PAPER · “Soi từng câu: 17/60 câu lúc đúng, lúc sai”

Ba lần chạy cùng cấu hình cho 38, 39, 39 câu đúng. Nhưng 17/60 câu lúc đúng lúc sai. Vì vậy trên 60 câu, chênh vài câu giữa hai phiên bản có thể chỉ là dao động. Vì vậy phép bỏ công cụ ở slide 50 đã được chạy lại trên 310 câu.

---

## Slide 55 · THÍ NGHIỆM · SO VỚI BASELINE · “So ba cách trên cùng câu hỏi, cùng mô hình”

Ba cách khác nhau ở mức tự quyết: E2E xem một lần, Fixed đi đúng ba bước, DVD tự chọn công cụ và lặp lại.

---

## Slide 56 · THÍ NGHIỆM · SO VỚI BASELINE · “DVD đúng nhất, nhưng cũng tốn nhất”

DVD hơn Fixed 8,6 điểm nhưng tốn 2,5 lần token và 3 lần thời gian. Khoảng tin cậy và so sánh với paper nằm ở phần chi tiết.

---

## Slide 57 · THÍ NGHIỆM · SO VỚI BASELINE · “DVD chạy thêm vòng, lợi thế không tăng theo”

Lợi thế lớn nhất ở khoảng giữa. Khi hết 8 vòng, DVD chỉ hơn Fixed 5 điểm mà tốn gấp 4 lần token.

---

## Slide 58 · THÍ NGHIỆM · ĐỘ PHỨC TẠP CỦA CÂU HỎI · “Nhóm đo câu hỏi bằng độ thưa bằng chứng f”

Nhóm đo độ phức tạp theo từng câu hỏi, bằng độ thưa f: đoạn chứa đáp án chiếm bao nhiêu phần của video. f càng nhỏ thì bằng chứng càng thưa.

Ví dụ bên phải: cùng một video lễ trao giải Nobel dài 66 phút 37 giây. Câu 1 có bằng chứng dài 11 phút 41 giây, 64 đoạn lấy đều trúng 11 đoạn. Câu 2 chỉ có 11 giây, không trúng đoạn nào. Cùng một video nhưng f khác nhau khoảng 64 lần.

---

## Slide 59 · THÍ NGHIỆM · ĐỘ PHỨC TẠP CỦA CÂU HỎI · “Kiểm chứng trên LVBench: bằng chứng thưa có lợi cho DVD?”

Dữ liệu là toàn bộ LVBench, vì tập này gán sẵn mốc thời gian của đoạn chứa đáp án nên tính được độ thưa f. Giả thuyết: bằng chứng càng thưa thì DVD hơn E2E càng nhiều, vì E2E lấy mẫu đều nên dễ trượt, còn DVD tự đi tìm. Nhóm xếp 1.547 câu theo f rồi cắt thành năm nhóm bằng nhau, chạy cả hai phương pháp trên cùng câu hỏi.

Biểu đồ thanh bên phải kiểm tra cơ chế: ở nhóm dày nhất, 64 đoạn của E2E trúng bằng chứng ở mọi câu; ở nhóm thưa nhất chỉ còn khoảng 6% số câu.

---

## Slide 60 · THÍ NGHIỆM · ĐỘ PHỨC TẠP CỦA CÂU HỎI · “Bằng chứng càng thưa, DVD có xu hướng càng lợi thế”

DVD hơn E2E ở cả năm nhóm. Khoảng cách đi từ +12 điểm ở nhóm dày nhất lên +20 ở nhóm thưa nhất. Giả thuyết đạt tiêu chí đã chốt trước, nhưng cận dưới chỉ vừa trên 0, nên nói là "có xu hướng", không nói "đã chứng minh".

---

## Slide 61 · THÍ NGHIỆM · HẠN CHẾ CỦA DVD · “Đưa DVD ra ngoài LVBench: đếm lỗi trên băng chuyền”

Câu hỏi: trong cả video có bao nhiêu chu kỳ bất thường? Lỗi rải khắp video nên không thể chỉ tìm vài đoạn.

---

## Slide 62 · THÍ NGHIỆM · HẠN CHẾ CỦA DVD · “Thêm bước đo, quy trình cố định vượt DVD”

Trên slide, “Fixed” là Fixed v1 và “Fixed + đo” là Fixed v2 trong báo cáo. Fixed + đo thắng DVD ở cả ba chỉ số. Nhưng Fixed thường thì không hơn, nên điểm mấu chốt là bước đo chứ không phải việc cố định quy trình. Latency: v2 47 s, DVD 110 s mỗi video.

---

## Slide 63 · THÍ NGHIỆM · HẠN CHẾ CỦA DVD · “Điểm mù của DVD: xem tới lỗi mà không nhận ra”

Vẫn là bài đếm chu kỳ bất thường trên băng chuyền, cộng cả 24 video. DVD mở đúng 71 trên 87 chu kỳ lỗi nhưng chỉ báo đúng 9. Vấn đề không nằm ở khâu tìm, mà ở khâu nhìn: VLM thường nói tốc độ đều.

---

## Slide 64 · THÍ NGHIỆM · HẠN CHẾ CỦA DVD · “Đưa thêm số đo, DVD vẫn đếm lệch nhiều”

Câu hỏi ở đây: nếu đưa cho DVD cùng số đo thì nó có đếm đúng hơn không? Chỉ hơn một chút: lệch trung bình 3,75 chu kỳ thay vì 4,17, trong khi Fixed + đo chỉ lệch 1,42. Không kết luận Fixed luôn hơn DVD: trên LVBench DVD vẫn hơn. Hai điểm yếu của thí nghiệm IPAD cần nói thẳng: ít clip lỗi và bỏ sót hẳn một kiểu lỗi. Kiểu lỗi bị bỏ sót là clip 08. Nhóm đã chạy DVD có cùng số đo (DVD+) trên 12 video test, 4 video đầu của mỗi độ dài.

Kết quả trên cùng 12 video: Fixed + đo đếm đúng 5/12, MAE 1,42, tìm được 29/49 lỗi; DVD có số đo 2/12, MAE 3,75, 2/49; DVD gốc 1/12, MAE 4,17, 5/49. Các số này khác slide 62 vì slide 62 tính trên đủ 24 video.

> *Ghi chú:* Nếu bị hỏi: một video DVD+ không ra đáp án vì prompt vượt 45K token, tính là đếm 0; bỏ video đó thứ tự không đổi (1,18 / 3,18 / 3,82). Ở 5/11 video còn lại agent không mở Clip Search, nơi chứa số đo, và DVD không được cho ngưỡng. Vì vậy chỉ nói "thêm số đo vào CSDL là chưa đủ", không nói "DVD đọc số đo rồi vẫn sai".

---

## Slide 65 · HẠN CHẾ CỦA DVD · TÌM CAPTION · “Tách lỗi tìm và lỗi đọc: tìm sai mất 20 điểm”

Nhóm muốn biết DVD mất điểm vì tìm sai đoạn hay vì caption không đủ thông tin. Cách thử: giữ nguyên câu hỏi, CSDL và LLM, chỉ đổi phần caption đưa cho LLM đọc.

Không cho caption nào: 34%, gần mức đoán mò 25% cộng với kiến thức sẵn có. Cho đọc 16 caption mà Clip Search tìm ra, giống DVD: 57%. Cho đọc caption của chính đoạn bằng chứng theo time_reference của LVBench, tức là giả sử tìm kiếm hoàn hảo: 77%. Khoảng 57 lên 77 (+20 điểm) là phần mất do khâu tìm kiếm: thông tin đúng đã nằm trong CSDL nhưng không được lấy lên. Trên 185 câu, Clip Search chỉ đưa đoạn bằng chứng vào top-16 ở 57% số câu. Khoảng 77 lên 100 là phần đọc đúng chỗ mà vẫn sai. Nhóm thử cho VLM Qwen2.5-VL-7B xem 16 khung hình của đúng đoạn đó: trong 26 câu kiểm tra được, chỉ 7 câu được cứu, ngang mức đoán mò. Vậy phần này không đơn giản là caption thiếu chi tiết. Lưu ý: đây là LLM đọc caption, không phải agent DVD đầy đủ; LLM là Qwen3.5-35B chứ không phải o3, embedding là nomic chứ không phải text-embedding-3-large.

Không mâu thuẫn với slide 68 và 76: ở đây LLM chỉ tìm một lượt rồi trả lời. Agent DVD đầy đủ được tìm lại nhiều lần, nên lỗi lớn nhất của nó là thấy bằng chứng mà vẫn sai.

---

## Slide 66 · HẠN CHẾ CỦA DVD · MỘT VÍ DỤ THẬT · “Lỗi tìm: caption có đáp án, Clip Search bỏ lỡ”

Một ví dụ thật trong 24 câu có cùng kiểu: Clip Search không đưa đoạn bằng chứng lên top-16, đọc top-16 thì sai, nhưng đọc caption của chính đoạn bằng chứng thì đúng. Câu hỏi: nhân vật chính lau mặt bằng gì khi bị đánh ngã trong trận đấu một mình; đáp án A, bằng tuyết trên mặt đất. Hai khung hình gốc ở 50:04 và 50:08: bàn tay vốc tuyết rồi áp lên mặt. Caption GPT-4.1 của đoạn 50:05 trong CSDL tả gần như nguyên văn đáp án: bàn tay ấn vào tuyết, vốc một nắm, đưa lên mặt áp vào má và trán. Thông tin đúng đã có sẵn. Nhưng Clip Search xếp đoạn này hạng 120 trên 723; đoạn đứng đầu là một cảnh đánh nhau khác ở 57:55. Đọc 16 caption đó, LLM chọn B, lau bằng tay áo. Đưa đúng caption của đoạn 50:05, LLM chọn A. Vì sao trượt: câu hỏi dùng từ của mạch truyện (nhân vật chính, bị đánh ngã, trận đấu một mình), caption tả hình ảnh (bàn tay, tuyết, má). Caption còn gọi nhân vật là “a young man”, “his”, trong khi câu hỏi nói “she”. Đúng thông tin nhưng khác cách diễn đạt, nên embedding không khớp.

---

## Slide 67 · HẠN CHẾ CỦA DVD · MỘT VÍ DỤ THẬT · “Lỗi đọc: tìm đúng chỗ, DVD vẫn trả lời sai”

Vấn đề thứ nhất: caption đúng có trong CSDL nhưng Clip Search không tìm ra. Vấn đề thứ hai: kể cả khi đã tìm đúng chỗ, DVD vẫn có thể trả lời sai, vì caption chung chung không ghi đúng chi tiết dùng để phân biệt các đáp án, và agent cũng không biết nên hỏi chi tiết nào. Đây là lỗi thật của DVD, chính paper đưa ra ở Hình 7, Phụ lục B.2, gọi là Frame Inspect Trap. Câu hỏi: vì sao người đàn ông cao lớn cắt xích ở 21:49? Đáp án đúng theo LVBench là B, để thổi tắt nến. Agent o3 làm 4 bước, đều quanh đúng thời điểm. Global Browse đoán là để mở cửa ngục. Frame Inspect lần 1 thấy đèn chùm nến rơi xuống và hành lang chìm vào bóng tối, tức là đã thấy đúng bằng chứng. Lần 2 thấy đèn rơi xuống sàn. Lần 3 hỏi có cắt xích để mở cổng không, câu trả lời là không. Cuối cùng agent chọn C, gài bẫy. Paper đánh dấu sai và giải thích agent không phân biệt được thông tin nào đáng tin. Nhóm tra thêm CSDL: caption đoạn 21:45 tả người kéo xích, kích hoạt một cơ cấu trên trần, báo trước nguy hiểm sắp đến, nên đọc caption dễ nghiêng về bẫy. Không caption nào nói nến tắt. Điểm mấu chốt: agent đã ở đúng chỗ, thậm chí đã thấy đèn rơi và tối đi, nhưng không có ai đặt câu hỏi phân biệt trực tiếp B với C: nến có tắt không. Trong thí nghiệm của nhóm, 42/185 câu (23%) đọc caption của đúng đoạn vẫn sai, cùng kiểu vấn đề này.

---

## Slide 68 · DVD CẢI TIẾN · VÌ SAO SAI · “Từ ba kiểu lỗi đến cải tiến của nhóm”

Ô nền xanh là bằng chứng cho từng kiểu sai. Hết bước: chạy đủ 15 bước, đọc nhiều clip nhất (78,5). Tìm sai chỗ: không clip nào nằm trong đoạn có đáp án. Thấy mà vẫn sai: đã đọc đúng đoạn, và khi đưa sẵn caption của đúng đoạn cho LLM thì vẫn sai 34/51 câu.

Mỗi kiểu lỗi dẫn tới một cách sửa. Kiểu thứ ba cần nhìn hình nên nằm ngoài bản chỉ dùng chữ.

> *Ghi chú:* Lưu ý: 34/51 gợi ý caption thiếu thông tin nên cần nhìn hình, nhưng chưa chứng minh nhìn hình sẽ sửa được. "0%" của kiểu Tìm sai chỗ là do định nghĩa nhóm, không phải phát hiện độc lập.

> *Ghi chú:* ĐÃ CHẤM LẠI (24/12/2026): bộ đọc đáp án cũ bỏ sót chữ cái ở dòng cuối của 10 câu DVD, tính cả 10 là "hết bước" dù agent dừng ở bước 3–11. Trong đó 5 câu thực ra đúng. Số cũ 40/24/48 (tổng 112) thành 30/26/51 (tổng 107). Các số 40/24/48, 112 và các số suy ra từ chúng trong phần chi tiết bên dưới là số cũ.

---

## Slide 69 · DVD CẢI TIẾN · TỔNG QUAN · “Điểm mới so với DVD: có mục lục trước khi tìm”

Câu trả lời ngắn nếu bị hỏi "cải tiến chỉ là thêm layer phải không?": Thêm tầng là phần nền. Nếu chỉ thêm tầng vào CSDL mà agent vẫn tìm như cũ thì các tầng đó không được dùng tới. Cải tiến gồm một phần dữ liệu và ba phần cách làm.

Dữ liệu (offline): hai tầng Event và Stage, LLM viết từ caption có sẵn.

Cách làm (online): (1) tổng quan các stage nằm sẵn trong prompt, thay cho công cụ Global Browse; (2) hai công cụ mới, chọn sự kiện rồi mới tìm clip trong đó; (3) tối đa 8 bước thay vì 15.

Nói thẳng: đây là thay đổi về cách tổ chức và truy xuất, không phải mô hình mới, không huấn luyện gì. Ý tưởng bộ nhớ phân cấp lấy cảm hứng từ VideoTapestry (arXiv 2610.06672).

> *Ghi chú:* Nguồn: dvd/hier_agent.py, reproduce/build_hierarchy.py.

---

## Slide 70 · DVD CẢI TIẾN · MỤC LỤC · “Điểm mới 1: mục lục hai tầng cho video dài”

Đi từ trên xuống là phóng to dần: 10 phút, 2 phút, 5 giây. Hai tầng mới do LLM tóm tắt từ caption, dựng một lần mỗi video, không cần VLM. CSDL gốc còn có tầng Global và Frame.

---

## Slide 71 · DVD CẢI TIẾN · DỰNG MỤC LỤC · “Dựng mục lục từ caption có sẵn, không xem lại video”

Hai lượt tóm tắt, từ dưới lên. Lượt 1: gom caption trong mỗi cửa sổ 120 giây (tối đa 24 clip), LLM viết một Event dài tối đa 120 từ: ai, làm gì, ở đâu, chữ trên màn hình, kèm mốc giờ. Lượt 2: gom 5 Event liên tiếp, LLM viết một Stage tối đa 100 từ. Chỉ đọc chữ, không xem lại frame, không cần VLM.

Video Oscar: 1.098 clip → 47 Event → 10 Stage, 57 lần gọi LLM, khoảng 183K token.

Trung bình trên 100 video đã dựng: 42 lần gọi LLM và 134K token mỗi video (tổng 4.181 lần gọi, 13,4 triệu token). Mỗi câu hỏi tiết kiệm khoảng 64K token so với DVD (110,1K còn 46,5K), nên dựng xong thì từ câu hỏi thứ 3 trên cùng video là có lời.

Hạn chế: cửa sổ 120 giây cố định, sự kiện nằm vắt qua mốc sẽ bị cắt đôi.

Đoạn gốc Event 02:00–04:00: "Brad Pitt, in a black tuxedo with shoulder-length blonde hair, rises to applause, walks to the stage, receives his Oscar statuette, and delivers an acceptance speech."

> *Ghi chú:* Lưu ý: 46,5K token/câu ở slide kết quả CHƯA gồm chi phí dựng này.

> *Ghi chú:* Nguồn: reproduce/build_hierarchy.py, lvbench_data/hier/*.json.

---

## Slide 72 · DVD CẢI TIẾN · CÁCH TÌM · “Điểm mới 2: khoanh vùng trước, tìm clip sau”

Bảng cho thấy khoanh vùng làm được gì: mỗi câu chỉ đọc khoảng 31 clip thay vì 51, và tỉ lệ clip nằm đúng đoạn có đáp án tăng từ 15,3% lên 21,4%. Tỉ lệ câu tìm thấy đoạn có đáp án thì gần như không đổi (66,0% và 66,3%), nên lợi ích là đọc ít nhiễu hơn, không phải tìm được nhiều hơn.

DVD gốc rải clip khắp video. Bản cải tiến đọc mục lục, chọn ba sự kiện rồi chỉ tìm trong đó, nên đọc 31 clip thay vì 51 mỗi câu.

> *Ghi chú:* Cách tính: đoạn có đáp án = time_reference của LVBench, dung sai 0 giây. "Tìm thấy" = có ít nhất một clip agent đọc nằm chồng lên đoạn đó. "Bước tới lần thấy đầu tiên" chỉ tính trên các câu có tìm thấy của từng bản, nên hai tập câu không trùng hẳn nhau. "Chọn trúng sự kiện" = trong các lần gọi event_locate của câu đó có ít nhất một sự kiện chồng lên đoạn có đáp án, 293 câu có gọi. 82,3% cao hơn 66,3% vì chọn đúng sự kiện 2 phút chưa chắc đọc trúng clip 5 giây; hai tỉ lệ cũng khác mẫu số. Nguồn: evidence_report.md, tính lại từ log ngày 24/12/2026 khớp hoàn toàn.

---

## Slide 73 · DVD CẢI TIẾN · VÍ DỤ THẬT · “Cùng một câu: DVD 15 bước sai, bản mới 3 bước đúng”

Câu hỏi gốc: "Where does the girl take the vampire after the exam?" (A) A playground (B) Her home (C) The principal room (D) A park. Đáp án D, đoạn 46:00–47:20.

DVD gốc: 10 lần Clip Search và 4 lần Global Browse. Các truy vấn gần như giống hệt nhau ("girl and vampire boy after the exam, what happens next, where do they go..."), nên kết quả cũng lặp lại. Hết 15 bước bị ép trả lời, chọn A (sai). Tổng khoảng 346K token, 68 lượt clip.

DVD cải tiến: (1) chọn sự kiện với truy vấn "girl takes vampire after exam", nhận E22 (44:00–46:00, có bài kiểm tra), E23 (46:00–48:00, ra công viên), E24; (2) tìm clip trong E22 và E23, nhận 16 clip; (3) trả lời D (đúng). Tổng khoảng 23K token.

Vì sao mục lục giúp: "sau bài kiểm tra" là quan hệ thứ tự. Mục lục ghi các sự kiện theo thời gian nên LLM thấy ngay sự kiện liền sau; tìm bằng embedding thì không biết thứ tự.

Phải nói rõ: đây là ví dụ được chọn. Trên 310 câu, bản cải tiến thắng 35 câu và thua 21 câu.

> *Ghi chú:* Nguồn: lvbench_full_dvd.jsonl và lvbench_A20_hier.jsonl, uid 412.

---

## Slide 74 · DVD CẢI TIẾN · KẾT QUẢ · “Bản mới: ít bước hơn, rẻ hơn, accuracy nhỉnh hơn”

Số bước giảm 35%, token lúc hỏi giảm 58%. Mức này chưa gồm chi phí dựng mục lục: khoảng 41K/câu trên mẫu này (95 video). Tính cả thì khoảng 88K so với 110K, tức giảm khoảng 20%. Hỏi càng nhiều câu trên một video thì phần này càng nhỏ. Accuracy cao hơn 4,5 điểm nhưng chưa có ý nghĩa thống kê (p = 0,081), nên chỉ nói "nhỉnh hơn", không nói "tốt hơn hẳn". Mẫu nhỏ, chạy một lần.

> *Ghi chú:* ĐÃ CHẤM LẠI (24/12/2026): bộ đọc đáp án cũ bỏ sót chữ cái ở dòng cuối. DVD thêm 5 câu đúng, bản cải tiến thêm 2 câu đúng. Số cũ: 63,5% và 69,0%, p = 0,043.

---

## Slide 75 · DVD CẢI TIẾN · TỪNG PHẦN GIÚP GÌ · “Điểm mới 3: dừng sớm, phần giảm token nhiều nhất”

Năm bản chạy trên cùng 60 câu. "Mục lục, 8 bước" chính là DVD cải tiến. "Nhắc" là câu trong prompt: có ngân sách N bước, đừng tìm lặp, trả lời ngay khi đủ bằng chứng. Hai bản mục lục vốn đã có câu này, DVD gốc thì không, nên phải thêm bản "DVD 8 bước + nhắc" để so công bằng.

Token/câu: DVD 15 bước 111,7K; DVD 8 bước 72,7K; DVD 8 bước + nhắc 54,2K; mục lục 15 bước 72,8K; mục lục 8 bước 46,2K.

Giới hạn 8 bước giảm 39K, thêm câu nhắc giảm tiếp 19K. So công bằng ở 8 bước, mục lục chỉ giảm thêm 8K (KTC 95%: giảm 18K đến tăng 3K), chưa có ý nghĩa.

Mục lục 15 bước có câu nhắc còn DVD 15 bước thì không, nên cặp đó không tách được riêng mục lục.

Accuracy: 38, 40, 38, 42 và 44 trên 60 câu. Mục lục 8 bước so với DVD 8 bước + nhắc: +8/−2, p = 0,11. Mục lục có xu hướng giúp accuracy nhưng chưa chứng minh được.

Bản "DVD 8 bước + nhắc" cũng bỏ 3 dòng prompt nói về Frame Inspect đã tắt. Kiểm riêng ở 15 bước, bỏ 3 dòng này gần như không đổi gì: 39/60, 108,8K token.

Số khác slide 74 vì slide đó tính trên đủ 310 câu (65,2% và 69,7%).

"Mục lục" ở đây là cả gói: tổng quan trong prompt, hai công cụ mới, bỏ Global Browse.

Token chưa gồm chi phí dựng mục lục: trung bình 134K mỗi video, dựng một lần, khoảng 41K/câu trên mẫu 310 câu (95 video).

Kết quả cũ trên 310 câu: DVD 8 bước cộng công cụ đọc theo mốc giờ đạt 209/310 (67,4%), 66,5K token.

Mỗi bản chạy một lần. Nguồn: experiments/smoke_ablation/report.md, mục 1 và 1b.

---

## Slide 76 · DVD CẢI TIẾN · CÒN LẠI · “Hướng tiếp theo: sửa lỗi “thấy mà vẫn sai””

Hết bước từ 30 còn 24, tìm sai chỗ từ 26 còn 25, thấy mà vẫn sai từ 51 còn 45. Mức giảm ở mỗi kiểu đều nhỏ. Lỗi lớn nhất vẫn là thấy mà vẫn sai, nên bước tiếp theo là thử cho agent nhìn hình. Số đã chấm lại ngày 24/12/2026 (số cũ 40/24/48 và 25/26/45).

---
