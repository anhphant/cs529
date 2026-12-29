# Kịch bản thuyết trình: phần thí nghiệm (slide v99)

Mỗi khối là lời dẫn cho một slide, lấy từ speaker notes. Phần **Ghi chú** in nghiêng là để chuẩn bị trả lời câu hỏi, không đọc thành tiếng. Số liệu chi tiết đầy đủ nằm trong speaker notes của file .pptx (mục “— CHI TIẾT —”).

---

## Slide 46 · DEEP VIDEO DISCOVERY · CS529 · NHÓM 5 · “Thí nghiệm và cải tiến”

Phần này có ba ý: so DVD với paper và với hai baseline, chỉ ra DVD yếu ở đâu, rồi trình bày bản cải tiến.

---

## Slide 47 · THÍ NGHIỆM · SO VỚI PAPER · “DVD của nhóm nằm trong khoảng điểm của paper”

Mỗi thanh là một kết quả trên LVBench. Xám là số in trong paper, xanh là nhóm tự chạy. Không đọc hai con số 74,2 là "bằng nhau": số câu và điều kiện chạy khác nhau, xem slide sau.

---

## Slide 48 · THÍ NGHIỆM · SO VỚI PAPER · “Điều kiện chạy khác nhau, chỉ nên so tham khảo”

Ba cột khác nhau ở nhiều điểm cùng lúc, nên không quy chênh lệch điểm cho riêng một yếu tố nào.

---

## Slide 49 · THÍ NGHIỆM · SO VỚI PAPER · “Giống paper: để agent tự tìm thì đúng nhiều hơn”

Cả paper và nhóm đều thấy cùng một thứ tự: xem trực tiếp thấp nhất, quy trình cố định ở giữa, agent cao nhất. So mức chênh trong từng bên, không so điểm tuyệt đối, vì mỗi bên dùng mô hình và số câu khác nhau. Hai cột 74,2 trùng nhau là ngẫu nhiên.

"Xem trực tiếp" và "quy trình cố định" của nhóm là hai baseline End-to-End và Fixed, giới thiệu kỹ ở slide 56.

---

## Slide 50 · THÍ NGHIỆM · SO VỚI PAPER · “Bỏ từng công cụ: kết quả của nhóm và paper”

Paper bỏ lần lượt từng công cụ; nhóm làm lại đủ cả ba phép. Clip Search và Global Browse chạy với hai bản Global Browse: bản trong code công bố (tìm theo truy vấn) và bản lấy đều như paper mô tả.

Clip Search: với bản lấy đều, bỏ đi giảm 7,4 điểm, cùng chiều với paper. Với code công bố chỉ giảm 1,6 điểm, slide sau giải thích vì sao.

Frame Inspect: giảm 5,4 điểm, cùng chiều với paper, nhưng hai bản còn khác số bước nên chưa quy hết cho công cụ này.

Global Browse: paper giảm ít nhất, 2,9 điểm. Ở nhóm, chênh lệch chưa có ý nghĩa ở cả hai bản.

---

## Slide 51 · THÍ NGHIỆM · SO VỚI PAPER · “Bỏ Clip Search: giảm rõ khi Global Browse không tìm thay”

Paper thấy bỏ Clip Search mất nhiều điểm nhất, 12,3 điểm. Lần đầu nhóm chỉ thấy giảm 1,6 điểm, nên đã kiểm tra lại vì sao.

Lý do: paper mô tả Global Browse lấy đều khung hình trên cả video. Còn trong code tác giả công bố, Global Browse tìm caption theo truy vấn, giống Clip Search. Vì vậy bỏ Clip Search xong, agent vẫn tìm được bằng Global Browse.

Nhóm sửa Global Browse thành lấy đều như paper rồi chạy lại 310 câu: bỏ Clip Search giảm 7,4 điểm, có ý nghĩa thống kê và cùng chiều với paper.

---

## Slide 52 · THÍ NGHIỆM · SO VỚI PAPER · “Số bước và mô hình: nhóm mới thử số bước”

Ngoài công cụ, paper còn thử giới hạn số bước và thay từng mô hình.

Số bước: paper giảm từ 15 xuống 8 bước chỉ mất 1,9 điểm. Nhóm thử trên 60 câu, 8 bước không thấp hơn 15 bước, nhưng mẫu nhỏ nên chưa kết luận được.

Mô hình: paper thấy LLM suy luận quan trọng nhất, thay o3 bằng GPT-4o mất 13,7 điểm. Nhóm chỉ có một LLM tự host là Qwen3.5-35B nên chưa làm phần này.

---

## Slide 53 · THÍ NGHIỆM · SO VỚI PAPER · “Bản xem ảnh gần paper, trừ nhóm suy luận”

Bản xem ảnh chênh paper không quá 2 điểm ở năm nhóm, riêng suy luận thấp hơn 7,3 điểm. Bản chỉ caption thấp hơn paper ở cả sáu nhóm, nhiều nhất ở tóm tắt, suy luận và định vị thời gian. Đây là so tham khảo: mô hình và số câu khác nhau, nhóm tóm tắt chỉ có 18 câu ở bản 500.

---

## Slide 54 · THÍ NGHIỆM · SO VỚI PAPER · “Tìm càng lâu, đúng càng ít: giống paper”

Mỗi câu hỏi được xếp vào một kiểu theo chuỗi công cụ agent đã gọi. Thứ tự accuracy giữa các kiểu giống paper. Khác paper: agent của nhóm hay kẹt ở Clip Search hơn, 39,6% so với 27,4%. Câu khó khiến agent tìm lâu hơn, nên không nói tìm lâu làm agent sai.

---

## Slide 55 · THÍ NGHIỆM · SO VỚI PAPER · “Tổng điểm ổn định, từng câu thì không”

Ba lần chạy cùng cấu hình cho 38, 39, 39 câu đúng. Nhưng 17/60 câu lúc đúng lúc sai. Vì vậy trên 60 câu, chênh vài câu giữa hai phiên bản có thể chỉ là dao động. Vì vậy phép bỏ công cụ ở slide 50 đã được chạy lại trên 310 câu.

---

## Slide 56 · THÍ NGHIỆM · SO VỚI BASELINE · “Cùng 500 câu hỏi, ba cách trả lời”

Ba cách khác nhau ở mức tự quyết: E2E xem một lần, Fixed đi đúng ba bước, DVD tự chọn công cụ và lặp lại.

---

## Slide 57 · THÍ NGHIỆM · SO VỚI BASELINE · “DVD đúng nhất, nhưng cũng tốn nhất”

DVD hơn Fixed 8,6 điểm nhưng tốn 2,5 lần token và 3 lần thời gian. Khoảng tin cậy và so sánh với paper nằm ở phần chi tiết.

---

## Slide 58 · THÍ NGHIỆM · DVD YẾU Ở ĐÂU · “Chạy nhiều vòng hơn, lợi thế không tăng theo”

Lợi thế lớn nhất ở khoảng giữa. Khi hết 8 vòng, DVD chỉ hơn Fixed 5 điểm mà tốn gấp 4 lần token.

---

## Slide 59 · THÍ NGHIỆM · DVD YẾU Ở ĐÂU · “Câu phức tạp: lợi thế của DVD chưa rõ”

DVD vẫn cao nhất ở nhóm A và B. Nhưng ở nhóm C, nơi ta kỳ vọng nhiều nhất, DVD chỉ bằng E2E. Phải nói rõ mỗi nhóm chỉ có 10 câu.

---

## Slide 60 · THÍ NGHIỆM · DVD YẾU Ở ĐÂU · “Đo độ phức tạp của video bằng C(V)”

Trước khi so sánh, cần một thước đo độ phức tạp không phụ thuộc vào kết quả của DVD. C(V) đo việc biết cảnh hiện tại thì đoán cảnh kế tiếp khó đến đâu.

---

## Slide 61 · THÍ NGHIỆM · DVD YẾU Ở ĐÂU · “Công thức C(V): cảnh kế tiếp khó đoán đến đâu”

Slide này giải thích công thức trước khi xem kết quả. Mỗi giây lấy một khung hình, CLIP đổi thành vector, K-means gom mọi khung của mọi video thành 32 cụm cảnh. Mỗi video thành một chuỗi số hiệu cụm. C(V) hỏi: biết giây này đang ở cụm nào, đoán cụm của giây sau khó đến đâu, đo bằng entropy có điều kiện, chia cho log₂ 32 = 5 bit để nằm trong khoảng 0 đến 1.

Ví dụ bên phải: 10 giây, chuỗi AAAABBBBCC. Từ A có 4 cặp, 3 giữ A, 1 sang B nên 0,81 bit; B tương tự; C chỉ có 1 cặp, giữ C, 0 bit. Lấy trung bình theo số cặp: 0,72 bit, chia 5 được 0,14, rơi vào nhóm 0,10–0,15.

Điểm cần nhớ: ở 1 khung/giây hầu hết cặp liền nhau cùng cụm, nên C(V) chủ yếu phản ánh video đổi cảnh dày hay thưa và thất thường đến đâu. Nó không đo câu hỏi khó hay bằng chứng nằm rải rác, nên không nhất thiết đi cùng lợi thế của DVD.

---

## Slide 62 · THÍ NGHIỆM · DVD YẾU Ở ĐÂU · “Video phức tạp hơn, chưa thấy DVD lợi thế hơn”

DVD hơn E2E ở cả năm nhóm. Nhưng nếu agent có lợi hơn khi video phức tạp hơn thì khoảng cách phải rộng dần, và số liệu không cho thấy điều đó.

---

## Slide 63 · THÍ NGHIỆM · DVD YẾU Ở ĐÂU · “Độ thưa bằng chứng: phần video thật sự cần xem”

C(V) đo video đổi cảnh dày hay thưa, không đo câu hỏi cần xem bao nhiêu phần của video. Vì vậy nhóm đổi sang thước đo f, tính cho từng câu hỏi: đoạn chứa đáp án chiếm bao nhiêu phần của video. f càng nhỏ thì bằng chứng càng thưa.

Ví dụ bên phải: cùng một video lễ trao giải Nobel dài 66 phút 37 giây. Câu 1 có bằng chứng dài 11 phút 41 giây, 64 đoạn lấy đều trúng 11 đoạn. Câu 2 chỉ có 11 giây, không trúng đoạn nào. Cùng video nên C(V) như nhau, nhưng f khác nhau khoảng 64 lần.

---

## Slide 64 · THÍ NGHIỆM · DVD YẾU Ở ĐÂU · “Thực nghiệm: chia câu hỏi theo độ thưa, so DVD với E2E”

Giả thuyết: bằng chứng càng thưa thì DVD hơn E2E càng nhiều, vì E2E lấy mẫu đều nên dễ trượt, còn DVD tự đi tìm. Nhóm xếp 1.547 câu theo f rồi cắt thành năm nhóm bằng nhau, chạy cả hai phương pháp trên cùng câu hỏi.

Biểu đồ thanh bên phải kiểm tra cơ chế: ở nhóm dày nhất, 64 đoạn của E2E trúng bằng chứng ở mọi câu; ở nhóm thưa nhất chỉ còn khoảng 6% số câu.

---

## Slide 65 · THÍ NGHIỆM · DVD YẾU Ở ĐÂU · “Bằng chứng càng thưa, DVD có xu hướng càng lợi thế”

DVD hơn E2E ở cả năm nhóm. Khoảng cách đi từ +12 điểm ở nhóm dày nhất lên +20 ở nhóm thưa nhất. Giả thuyết đạt tiêu chí đã chốt trước, nhưng cận dưới chỉ vừa trên 0, nên nói là "có xu hướng", không nói "đã chứng minh".

---

## Slide 66 · THÍ NGHIỆM · DVD YẾU Ở ĐÂU · “Bài thử mới: đếm lỗi trên cả video”

Câu hỏi: trong cả video có bao nhiêu chu kỳ bất thường? Lỗi rải khắp video nên không thể chỉ tìm vài đoạn.

---

## Slide 67 · THÍ NGHIỆM · DVD YẾU Ở ĐÂU · “Có bước đo, pipeline cố định thắng DVD”

Trên slide, “Fixed” là Fixed v1 và “Fixed + đo” là Fixed v2 trong báo cáo. Fixed + đo thắng DVD ở cả ba chỉ số. Nhưng Fixed thường thì không hơn, nên điểm mấu chốt là bước đo chứ không phải việc cố định quy trình. Latency: v2 47 s, DVD 110 s mỗi video.

---

## Slide 68 · THÍ NGHIỆM · DVD YẾU Ở ĐÂU · “DVD đã nhìn vào lỗi mà không nhận ra”

DVD mở đúng 71 trên 87 chu kỳ lỗi nhưng chỉ báo đúng 9. Vấn đề không nằm ở khâu tìm, mà ở khâu nhìn: VLM thường nói tốc độ đều.

---

## Slide 69 · THÍ NGHIỆM · DVD YẾU Ở ĐÂU · “DVD có số đo vẫn kém, nhưng bài thử còn hẹp”

Không kết luận Fixed luôn hơn DVD: trên LVBench DVD vẫn hơn. Hai điểm yếu của thí nghiệm IPAD cần nói thẳng: ít clip lỗi và bỏ sót hẳn một kiểu lỗi. Kiểu lỗi bị bỏ sót là clip 08. Ô thứ ba: đã chạy DVD có cùng số đo (DVD+) trên 12 video test, 4 video đầu của mỗi độ dài.

Kết quả trên cùng 12 video: Fixed + đo đếm đúng 5/12, MAE 1,42, tìm được 29/49 lỗi; DVD có số đo 2/12, MAE 3,75, 2/49; DVD gốc 1/12, MAE 4,17, 5/49. Các số này khác slide trước vì slide trước tính trên đủ 24 video.

> *Ghi chú:* Nếu bị hỏi: một video DVD+ không ra đáp án vì prompt vượt 45K token, tính là đếm 0; bỏ video đó thứ tự không đổi (1,18 / 3,18 / 3,82). Ở 5/11 video còn lại agent không mở Clip Search, nơi chứa số đo, và DVD không được cho ngưỡng. Vì vậy chỉ nói "thêm số đo vào CSDL là chưa đủ", không nói "DVD đọc số đo rồi vẫn sai".

---

## Slide 70 · HƯỚNG NGHIÊN CỨU · THÍ NGHIỆM · “CSDL caption của DVD có thật sự hiệu quả?”

Câu hỏi nhóm đặt ra: CSDL caption mà DVD xây sẵn có thật sự hiệu quả không, và nếu không thì hỏng ở đâu. Cách DVD dùng CSDL: video cắt thành đoạn 5 giây, GPT-4.1 xem 10 khung hình của mỗi đoạn rồi viết một caption. Khi có câu hỏi, Clip Search so câu hỏi với mọi caption bằng embedding và lấy 16 caption gần nhất; LLM đọc chúng để trả lời. Nhóm giữ nguyên CSDL và LLM, chỉ đổi thứ LLM được đọc. Một: không có caption, để biết LLM đoán được bao nhiêu. Hai: top-16 của Clip Search, giống DVD. Ba: caption của chính đoạn chứa bằng chứng; LVBench có trường time_reference ghi khoảng thời gian này, nên có thể giả lập một Clip Search hoàn hảo. So hai với ba cho biết mất bao nhiêu do tìm kiếm; khoảng cách từ ba tới 100% cho biết bao nhiêu câu mà kể cả đọc đúng chỗ vẫn sai. Lưu ý: nhóm không có API OpenAI nên dùng embedding nomic thay text-embedding-3-large và LLM Qwen3.5-35B của công ty thay o3; đây là LLM đọc caption, không phải agent DVD đầy đủ.

---

## Slide 71 · HƯỚNG NGHIÊN CỨU · BẰNG CHỨNG 1 · “DVD mất điểm ở đâu: tìm sai chỗ hay caption thiếu?”

Thí nghiệm: cùng một câu hỏi, cho LLM trả lời theo 3 cách. Không cho caption nào: 34%, gần mức đoán mò 25% cộng với kiến thức sẵn có. Cho đọc 16 caption mà Clip Search tìm ra, giống DVD: 57%. Cho đọc caption của chính đoạn bằng chứng theo time_reference của LVBench, tức là giả sử tìm kiếm hoàn hảo: 77%. Khoảng 57 lên 77 (+20 điểm) là phần mất do khâu tìm kiếm: thông tin đúng đã nằm trong CSDL nhưng không được lấy lên. Trên 185 câu, Clip Search chỉ đưa đoạn bằng chứng vào top-16 ở 57% số câu. Khoảng 77 lên 100 là phần đọc đúng chỗ mà vẫn sai. Nhóm thử cho VLM Qwen2.5-VL-7B xem 16 khung hình của đúng đoạn đó: trong 26 câu kiểm tra được, chỉ 7 câu được cứu, ngang mức đoán mò. Vậy phần này không đơn giản là caption thiếu chi tiết. Lưu ý: đây là LLM đọc caption, không phải agent DVD đầy đủ; LLM là Qwen3.5-35B chứ không phải o3, embedding là nomic chứ không phải text-embedding-3-large.

Không mâu thuẫn với slide 76 và 87: ở đây LLM chỉ tìm một lượt rồi trả lời. Agent DVD đầy đủ được tìm lại nhiều lần, nên lỗi lớn nhất của nó là thấy bằng chứng mà vẫn sai.

---

## Slide 72 · HƯỚNG NGHIÊN CỨU · MỘT VÍ DỤ THẬT · “Caption có đáp án, nhưng Clip Search không tìm ra”

Một ví dụ thật trong 24 câu có cùng kiểu: Clip Search không đưa đoạn bằng chứng lên top-16, đọc top-16 thì sai, nhưng đọc caption của chính đoạn bằng chứng thì đúng. Câu hỏi: nhân vật chính lau mặt bằng gì khi bị đánh ngã trong trận đấu một mình; đáp án A, bằng tuyết trên mặt đất. Hai khung hình gốc ở 50:04 và 50:08: bàn tay vốc tuyết rồi áp lên mặt. Caption GPT-4.1 của đoạn 50:05 trong CSDL tả gần như nguyên văn đáp án: bàn tay ấn vào tuyết, vốc một nắm, đưa lên mặt áp vào má và trán. Thông tin đúng đã có sẵn. Nhưng Clip Search xếp đoạn này hạng 120 trên 723; đoạn đứng đầu là một cảnh đánh nhau khác ở 57:55. Đọc 16 caption đó, LLM chọn B, lau bằng tay áo. Đưa đúng caption của đoạn 50:05, LLM chọn A. Vì sao trượt: câu hỏi dùng từ của mạch truyện (nhân vật chính, bị đánh ngã, trận đấu một mình), caption tả hình ảnh (bàn tay, tuyết, má). Caption còn gọi nhân vật là “a young man”, “his”, trong khi câu hỏi nói “she”. Đúng thông tin nhưng khác cách diễn đạt, nên embedding không khớp.

---

## Slide 73 · HƯỚNG NGHIÊN CỨU · VẤN ĐỀ THỨ HAI · “Vấn đề 2: tìm đúng chỗ, DVD vẫn trả lời sai”

Vấn đề thứ nhất: caption đúng có trong CSDL nhưng Clip Search không tìm ra. Vấn đề thứ hai: kể cả khi đã tìm đúng chỗ, DVD vẫn có thể trả lời sai, vì caption chung chung không ghi đúng chi tiết dùng để phân biệt các đáp án, và agent cũng không biết nên hỏi chi tiết nào. Đây là lỗi thật của DVD, chính paper đưa ra ở Hình 7, Phụ lục B.2, gọi là Frame Inspect Trap. Câu hỏi: vì sao người đàn ông cao lớn cắt xích ở 21:49? Đáp án đúng theo LVBench là B, để thổi tắt nến. Agent o3 làm 4 bước, đều quanh đúng thời điểm. Global Browse đoán là để mở cửa ngục. Frame Inspect lần 1 thấy đèn chùm nến rơi xuống và hành lang chìm vào bóng tối, tức là đã thấy đúng bằng chứng. Lần 2 thấy đèn rơi xuống sàn. Lần 3 hỏi có cắt xích để mở cổng không, câu trả lời là không. Cuối cùng agent chọn C, gài bẫy. Paper đánh dấu sai và giải thích agent không phân biệt được thông tin nào đáng tin. Nhóm tra thêm CSDL: caption đoạn 21:45 tả người kéo xích, kích hoạt một cơ cấu trên trần, báo trước nguy hiểm sắp đến, nên đọc caption dễ nghiêng về bẫy. Không caption nào nói nến tắt. Điểm mấu chốt: agent đã ở đúng chỗ, thậm chí đã thấy đèn rơi và tối đi, nhưng không có ai đặt câu hỏi phân biệt trực tiếp B với C: nến có tắt không. Trong thí nghiệm của nhóm, 42/185 câu (23%) đọc caption của đúng đoạn vẫn sai, cùng kiểu vấn đề này.

---

## Slide 74 · HƯỚNG NGHIÊN CỨU · ĐỀ XUẤT · BƯỚC 1 · “Đề xuất”

Phương pháp đề xuất có hai bước, theo ý tưởng của PACE. Bước 1 sửa chính CSDL, nhắm vào vấn đề 1: caption đúng có sẵn nhưng tìm không ra. CSDL của DVD viết một lần cho cả video, mỗi đoạn một caption chung, không biết sau này sẽ bị hỏi gì. Bước 1 làm ngược lại: khi có câu hỏi, LLM đọc câu hỏi và rút ra 1 đến 3 yếu tố cần để ý, mỗi yếu tố vài từ, ví dụ thực thể, hành động, thuộc tính, thời điểm, đếm, chữ trên màn hình. Ở bước này cố ý chưa đưa 4 đáp án, để ghi chép không bị viết thiên về đáp án nào. Sau đó VLM xem lại từng đoạn 10 giây và ghi chép đúng theo các yếu tố đó. Có thể hình dung CSDL mới như một bảng: mỗi đoạn là một hàng, mỗi yếu tố là một cột; ô ghi có hay không, bằng chứng là gì, xảy ra trong khoảng thời gian nào. Với ví dụ lau mặt bằng tuyết: hai yếu tố là nhân vật chính bị đánh ngã và thứ dùng để lau mặt. Ô của đoạn 50:00–50:10 ở cột thứ hai ghi thẳng vốc tuyết dưới đất áp lên mặt. Tìm theo yếu tố này là trúng ngay, thay vì đứng hạng 120 như khi so câu hỏi với caption chung. Nội dung trong bảng là nhóm minh họa. Cái giá phải trả: CSDL phải dựng lại cho từng câu hỏi, tốn hơn nhiều so với caption một lần của DVD.

---

## Slide 75 · HƯỚNG NGHIÊN CỨU · ĐỀ XUẤT · BƯỚC 2 · “Bước 2: biến đáp án thành câu hỏi kiểm chứng”

Bước 2 nhắm vào vấn đề 2: đã tìm đúng chỗ nhưng vẫn chọn sai vì không biết chi tiết nào quyết định đáp án. Lúc này agent mới được xem 4 đáp án: viết CSDL không nhìn đáp án, đọc thì có nhìn đáp án. Agent tách câu hỏi và 4 đáp án thành vài tiêu chí, mỗi tiêu chí phân biệt được ít nhất hai đáp án. Với từng tiêu chí, agent tìm trong CSDL đã dựng ở bước 1; nếu chữ chưa đủ thì mới xem ảnh gốc, nhưng giờ hỏi đúng câu cần hỏi. Agent chỉ chốt khi mọi tiêu chí đã có lời giải. Áp vào câu DVD làm sai ở slide trước. Tiêu chí cửa ngục có mở: chính DVD đã xem ảnh và được trả lời là không, loại A. Tiêu chí ánh nến có tắt: DVD cũng đã thấy đèn chùm nến rơi và hành lang tối, đủ để giữ B. Với C và D, agent cũng kiểm bằng câu hỏi riêng như vậy; nhóm không có kết quả thật cho hai tiêu chí này nên không điền kết luận. Điểm khác với DVD: DVD có đủ bằng chứng nhưng không gắn chúng với từng đáp án, nên bị caption nói về cơ cấu và nguy hiểm kéo về phía bẫy. Khi mỗi đáp án được biến thành một câu hỏi kiểm chứng, bằng chứng đèn rơi và tối đi trả lời thẳng cho B. Tóm lại: bước 1 sửa khâu tìm, bước 2 sửa khâu đọc. Nhóm chưa chạy phương pháp này; đây là đề xuất.

---

## Slide 76 · DVD CẢI TIẾN · VÌ SAO SAI · “DVD sai theo ba kiểu, bản cải tiến nhắm vào hai”

Ô nền xanh là bằng chứng cho từng kiểu sai. Hết bước: chạy đủ 15 bước, đọc nhiều clip nhất (78,5). Tìm sai chỗ: không clip nào nằm trong đoạn có đáp án. Thấy mà vẫn sai: đã đọc đúng đoạn, và khi đưa sẵn caption của đúng đoạn cho LLM thì vẫn sai 34/51 câu.

Mỗi kiểu lỗi dẫn tới một cách sửa. Kiểu thứ ba cần nhìn hình nên nằm ngoài bản chỉ dùng chữ.

> *Ghi chú:* Lưu ý: 34/51 gợi ý caption thiếu thông tin nên cần nhìn hình, nhưng chưa chứng minh nhìn hình sẽ sửa được. "0%" của kiểu Tìm sai chỗ là do định nghĩa nhóm, không phải phát hiện độc lập.

> *Ghi chú:* ĐÃ CHẤM LẠI (24/12/2026): bộ đọc đáp án cũ bỏ sót chữ cái ở dòng cuối của 10 câu DVD, tính cả 10 là "hết bước" dù agent dừng ở bước 3–11. Trong đó 5 câu thực ra đúng. Số cũ 40/24/48 (tổng 112) thành 30/26/51 (tổng 107). Các số 40/24/48, 112 và các số suy ra từ chúng trong phần chi tiết bên dưới là số cũ.

---

## Slide 77 · DVD CẢI TIẾN · TỔNG QUAN · “Không chỉ thêm tầng, mà đổi cả cách tìm”

Câu trả lời ngắn nếu bị hỏi "cải tiến chỉ là thêm layer phải không?": Thêm tầng là phần nền. Nếu chỉ thêm tầng vào CSDL mà agent vẫn tìm như cũ thì các tầng đó không được dùng tới. Cải tiến gồm một phần dữ liệu và ba phần cách làm.

Dữ liệu (offline): hai tầng Event và Stage, LLM viết từ caption có sẵn.

Cách làm (online): (1) tổng quan các stage nằm sẵn trong prompt, thay cho công cụ Global Browse; (2) hai công cụ mới, chọn sự kiện rồi mới tìm clip trong đó; (3) tối đa 8 bước thay vì 15.

Nói thẳng: đây là thay đổi về cách tổ chức và truy xuất, không phải mô hình mới, không huấn luyện gì. Ý tưởng bộ nhớ phân cấp lấy cảm hứng từ VideoTapestry (arXiv 2610.06672).

> *Ghi chú:* Nguồn: dvd/hier_agent.py, reproduce/build_hierarchy.py.

---

## Slide 78 · DVD CẢI TIẾN · THIẾT KẾ · “Giữ khung DVD, thay ba chỗ”

Giữ nguyên CSDL caption, vòng lặp agent và LLM. Chỉ thay ba chỗ này.

---

## Slide 79 · DVD CẢI TIẾN · MỤC LỤC · “Thêm hai tầng làm mục lục cho video”

Đi từ trên xuống là phóng to dần: 10 phút, 2 phút, 5 giây. Hai tầng mới do LLM tóm tắt từ caption, dựng một lần mỗi video, không cần VLM. CSDL gốc còn có tầng Global và Frame.

---

## Slide 80 · DVD CẢI TIẾN · DỰNG MỤC LỤC · “LLM viết mục lục từ caption có sẵn”

Hai lượt tóm tắt, từ dưới lên. Lượt 1: gom caption trong mỗi cửa sổ 120 giây (tối đa 24 clip), LLM viết một Event dài tối đa 120 từ: ai, làm gì, ở đâu, chữ trên màn hình, kèm mốc giờ. Lượt 2: gom 5 Event liên tiếp, LLM viết một Stage tối đa 100 từ. Chỉ đọc chữ, không xem lại frame, không cần VLM.

Video Oscar: 1.098 clip → 47 Event → 10 Stage, 57 lần gọi LLM, khoảng 183K token.

Trung bình trên 100 video đã dựng: 42 lần gọi LLM và 134K token mỗi video (tổng 4.181 lần gọi, 13,4 triệu token). Mỗi câu hỏi tiết kiệm khoảng 64K token so với DVD (110,1K còn 46,5K), nên dựng xong thì từ câu hỏi thứ 3 trên cùng video là có lời.

Hạn chế: cửa sổ 120 giây cố định, sự kiện nằm vắt qua mốc sẽ bị cắt đôi.

Đoạn gốc Event 02:00–04:00: "Brad Pitt, in a black tuxedo with shoulder-length blonde hair, rises to applause, walks to the stage, receives his Oscar statuette, and delivers an acceptance speech."

> *Ghi chú:* Lưu ý: 46,5K token/câu ở slide kết quả CHƯA gồm chi phí dựng này.

> *Ghi chú:* Nguồn: reproduce/build_hierarchy.py, lvbench_data/hier/*.json.

---

## Slide 81 · DVD CẢI TIẾN · CÁCH TÌM · “Khoanh vùng trước, tìm clip sau”

Bảng cho thấy khoanh vùng làm được gì: mỗi câu chỉ đọc khoảng 31 clip thay vì 51, và tỉ lệ clip nằm đúng đoạn có đáp án tăng từ 15,3% lên 21,4%. Tỉ lệ câu tìm thấy đoạn có đáp án thì gần như không đổi (66,0% và 66,3%), nên lợi ích là đọc ít nhiễu hơn, không phải tìm được nhiều hơn.

DVD gốc rải clip khắp video. Bản cải tiến đọc mục lục, chọn ba sự kiện rồi chỉ tìm trong đó, nên đọc 31 clip thay vì 51 mỗi câu.

> *Ghi chú:* Cách tính: đoạn có đáp án = time_reference của LVBench, dung sai 0 giây. "Tìm thấy" = có ít nhất một clip agent đọc nằm chồng lên đoạn đó. "Bước tới lần thấy đầu tiên" chỉ tính trên các câu có tìm thấy của từng bản, nên hai tập câu không trùng hẳn nhau. "Chọn trúng sự kiện" = trong các lần gọi event_locate của câu đó có ít nhất một sự kiện chồng lên đoạn có đáp án, 293 câu có gọi. 82,3% cao hơn 66,3% vì chọn đúng sự kiện 2 phút chưa chắc đọc trúng clip 5 giây; hai tỉ lệ cũng khác mẫu số. Nguồn: evidence_report.md, tính lại từ log ngày 24/12/2026 khớp hoàn toàn.

---

## Slide 82 · DVD CẢI TIẾN · HAI CÔNG CỤ MỚI · “LLM chọn vùng, embedding chọn clip”

Công cụ 1, event_locate: một lần gọi LLM phụ đọc toàn bộ mục lục Stage và Event, trả về 3 Event có khả năng chứa bằng chứng nhất, kèm mốc giờ và tóm tắt. LLM hợp với việc này vì phải hiểu thứ tự và ngữ cảnh ("sau bài kiểm tra").

Công cụ 2, event_clip_search: tìm bằng embedding như DVD, nhưng chỉ trong các Event đã chọn, trả về tối đa 16 clip theo thứ tự thời gian. Ba Event có tối đa 72 clip, so với hơn nghìn clip của cả video.

Dự phòng: Clip Search của DVD trên toàn video. Agent dùng nó ở 125/310 câu (40%), nên phần dự phòng này quan trọng, không phải chi tiết phụ. Số lượt gọi: chọn sự kiện 440, tìm trong sự kiện 389, tìm toàn video 260.

Chọn trúng sự kiện: 82,3% trên 293 câu có gọi công cụ chọn và có đáp án thời gian. 294/310 câu có gọi công cụ chọn.

Clip nằm đúng đoạn có đáp án: tìm trong sự kiện 21,9%, tìm toàn video khi làm dự phòng 20,5%, DVD gốc 15,3%. Hai công cụ của bản cải tiến gần như ngang nhau, nên không nói riêng việc khoanh vùng làm tăng tỉ lệ này. Số 21,4% ở slide trước là gộp cả hai.

> *Ghi chú:* Nguồn: log lvbench_A20_hier.jsonl, evidence_report.md.

---

## Slide 83 · DVD CẢI TIẾN · VÍ DỤ THẬT · “Cùng một câu hỏi: 15 bước sai, 3 bước đúng”

Câu hỏi gốc: "Where does the girl take the vampire after the exam?" (A) A playground (B) Her home (C) The principal room (D) A park. Đáp án D, đoạn 46:00–47:20.

DVD gốc: 10 lần Clip Search và 4 lần Global Browse. Các truy vấn gần như giống hệt nhau ("girl and vampire boy after the exam, what happens next, where do they go..."), nên kết quả cũng lặp lại. Hết 15 bước bị ép trả lời, chọn A (sai). Tổng khoảng 346K token, 68 lượt clip.

DVD cải tiến: (1) chọn sự kiện với truy vấn "girl takes vampire after exam", nhận E22 (44:00–46:00, có bài kiểm tra), E23 (46:00–48:00, ra công viên), E24; (2) tìm clip trong E22 và E23, nhận 16 clip; (3) trả lời D (đúng). Tổng khoảng 23K token.

Vì sao mục lục giúp: "sau bài kiểm tra" là quan hệ thứ tự. Mục lục ghi các sự kiện theo thời gian nên LLM thấy ngay sự kiện liền sau; tìm bằng embedding thì không biết thứ tự.

Phải nói rõ: đây là ví dụ được chọn. Trên 310 câu, bản cải tiến thắng 35 câu và thua 21 câu.

> *Ghi chú:* Nguồn: lvbench_full_dvd.jsonl và lvbench_A20_hier.jsonl, uid 412.

---

## Slide 84 · DVD CẢI TIẾN · KẾT QUẢ · “Ít bước hơn, rẻ hơn, accuracy nhỉnh hơn”

Số bước giảm 35%, token lúc hỏi giảm 58%. Mức này chưa gồm chi phí dựng mục lục: khoảng 41K/câu trên mẫu này (95 video). Tính cả thì khoảng 88K so với 110K, tức giảm khoảng 20%. Hỏi càng nhiều câu trên một video thì phần này càng nhỏ. Accuracy cao hơn 4,5 điểm nhưng chưa có ý nghĩa thống kê (p = 0,081), nên chỉ nói "nhỉnh hơn", không nói "tốt hơn hẳn". Mẫu nhỏ, chạy một lần.

> *Ghi chú:* ĐÃ CHẤM LẠI (24/12/2026): bộ đọc đáp án cũ bỏ sót chữ cái ở dòng cuối. DVD thêm 5 câu đúng, bản cải tiến thêm 2 câu đúng. Số cũ: 63,5% và 69,0%, p = 0,043.

---

## Slide 85 · DVD CẢI TIẾN · TỪNG PHẦN GIÚP GÌ · “Token giảm chủ yếu nhờ dừng sớm”

Năm bản chạy trên cùng 60 câu. "Mục lục, 8 bước" chính là DVD cải tiến. "Nhắc" là câu trong prompt: có ngân sách N bước, đừng tìm lặp, trả lời ngay khi đủ bằng chứng. Hai bản mục lục vốn đã có câu này, DVD gốc thì không, nên phải thêm bản "DVD 8 bước + nhắc" để so công bằng.

Token/câu: DVD 15 bước 111,7K; DVD 8 bước 72,7K; DVD 8 bước + nhắc 54,2K; mục lục 15 bước 72,8K; mục lục 8 bước 46,2K.

Giới hạn 8 bước giảm 39K, thêm câu nhắc giảm tiếp 19K. So công bằng ở 8 bước, mục lục chỉ giảm thêm 8K (KTC 95%: giảm 18K đến tăng 3K), chưa có ý nghĩa.

Mục lục 15 bước có câu nhắc còn DVD 15 bước thì không, nên cặp đó không tách được riêng mục lục.

Accuracy: 38, 40, 38, 42 và 44 trên 60 câu. Mục lục 8 bước so với DVD 8 bước + nhắc: +8/−2, p = 0,11. Mục lục có xu hướng giúp accuracy nhưng chưa chứng minh được.

Bản "DVD 8 bước + nhắc" cũng bỏ 3 dòng prompt nói về Frame Inspect đã tắt. Kiểm riêng ở 15 bước, bỏ 3 dòng này gần như không đổi gì: 39/60, 108,8K token.

Số khác slide 84 vì slide đó tính trên đủ 310 câu (65,2% và 69,7%).

"Mục lục" ở đây là cả gói: tổng quan trong prompt, hai công cụ mới, bỏ Global Browse.

Token chưa gồm chi phí dựng mục lục: trung bình 134K mỗi video, dựng một lần, khoảng 41K/câu trên mẫu 310 câu (95 video).

Kết quả cũ trên 310 câu: DVD 8 bước cộng công cụ đọc theo mốc giờ đạt 209/310 (67,4%), 66,5K token.

Mỗi bản chạy một lần. Nguồn: experiments/smoke_ablation/report.md, mục 1 và 1b.

---

## Slide 86 · DVD CẢI TIẾN · CƠ CHẾ · “Tìm thấy như nhau, nhưng đọc ít clip hơn”

Hai bản tìm thấy bằng chứng ngang nhau. Bản cải tiến đọc ít clip hơn 40%. Khi cả hai cùng thấy bằng chứng, nó đúng 70,4% so với 65,1%, nhưng chênh lệch này chưa có ý nghĩa thống kê (p = 0,163). Đây mới là tương quan. Số đã chấm lại ngày 24/12/2026.

---

## Slide 87 · DVD CẢI TIẾN · CÒN LẠI · ““Thấy mà vẫn sai” vẫn là lỗi lớn nhất”

Hết bước từ 30 còn 24, tìm sai chỗ từ 26 còn 25, thấy mà vẫn sai từ 51 còn 45. Mức giảm ở mỗi kiểu đều nhỏ. Lỗi lớn nhất vẫn là thấy mà vẫn sai, nên bước tiếp theo là thử cho agent nhìn hình. Số đã chấm lại ngày 24/12/2026 (số cũ 40/24/48 và 25/26/45).

---
