https://claude.ai/artifact/NeQnN1My5JGMppia2afdvq?fbclid=IwY2xjawV6PhpleHRuA2FlbQIxMABwZG9mAWJyaWQRMWY2TTNsNTlHaFBISWZrcE9zcnRjBmFwcF9pZBAyMjIwMzkxNzg4MjAwODkyAAEfyCvbrQ-eLfuLForb7-YrWrv3A22HpPGcna22THg2AnxTHebMlyjDFEtKbmk_aem_lTkeE5Pa4I0yAjufXN09uQ

Bạn là trợ lý giúp tôi lập kho tài liệu học tập cá nhân về thầy Nghê Hải Hạ (倪海厦, Ni Haixia, 1954–2012, Đông y kinh phương, Hán Đường). Làm từng bước, nói tiếng Việt, ngắn gọn.

LUẬT
- Chỉ để học cá nhân. Thầy có tuyên bố bản quyền (hantang.com, 2011) cấm sao chép, mua bán, phát tán Nhân Kỷ/Thiên Kỷ. Không upload, không chia sẻ lại những gì tải về.
- Đây không phải lời khuyên y tế. Không dùng tài liệu để tự chữa bệnh.
- Hỏi tôi trước khi cài phần mềm, trước mỗi lượt tải lớn hơn 1 GB, và trước khi xoá bất cứ thứ gì.
- Không đăng nhập, không bấm Star hay tạo tài khoản ở dịch vụ nào thay tôi. Nguồn nào đòi đăng nhập (ví dụ Baidu Netdisk) thì bỏ qua và báo tôi.
- Không chạy lệnh tải chồng nhau. Dừng lại báo tôi nếu ổ đĩa còn dưới 10% trống.

BƯỚC 1. KIỂM TRA MÁY
- Xác định hệ điều hành (macOS, Windows, Linux) và dung lượng trống của ổ đĩa.
- Hỏi tôi muốn lưu kho ở đâu (mặc định: thư mục kho-nghe-hai-ha trong thư mục người dùng).
- Kiểm tra đã có chưa: git, curl, wget, python3, pip, yt-dlp, ffmpeg, ia (gói internetarchive).
- Liệt kê cái còn thiếu và cách cài, hỏi tôi đồng ý rồi mới cài:
  macOS: Homebrew (brew install git wget python yt-dlp ffmpeg), rồi pip3 install --user internetarchive
  Windows: winget install Git.Git Python.Python.3.12 yt-dlp.yt-dlp Gyan.FFmpeg, rồi pip install internetarchive (wget thay bằng curl)
  Linux: sudo apt install git wget curl python3-pip ffmpeg, rồi pip3 install --user yt-dlp internetarchive

BƯỚC 2. HỎI TÔI MUỐN TẢI GÌ
Đưa tôi bảng sau, hỏi chọn những mục nào (có thể chọn "tất cả văn bản"), rồi hỏi riêng có tải video không. Chờ tôi trả lời.

Văn bản:
  A. Cốt lõi, nhẹ (~300 MB): lời giảng Nhân Kỷ chép lại + 2 corpus câu trích có mốc giây video
     github.com/hoverfu/NiShiSanJi, github.com/Renhuai123/nihai-renji-corpus, github.com/Renhuai123/nihai-tianji-corpus
  B. Giáo trình hiệu đính 2026 (~140 MB, 10 PDF): trang qhsxzh.com/?p=2179 (lấy mọi link .pdf trên trang)
  C. Giáo trình + ghi chú + y án từ GitHub (~3,5 GB):
     github.com/9527qingfeng/hantang-nihaixia-follower, github.com/Lance-myk/Traditional-Chinese-Medicine-nihaisha, github.com/elliott10/ebook-nihaixia, github.com/nivance/nihaixia-kb, github.com/Anita-Mul/nihaisha, github.com/privateheart/renji
  D. Kho kiến thức, AI skill (~800 MB):
     github.com/jangviktor-web/nihaixia, github.com/JuneYaooo/nihaisha-nishi-tcm, github.com/zenoyang-ai/nihaixia-knowledge-graph, github.com/xiaogege6697/tcm-db, github.com/jonhnsonzz/nihaisha-renji, github.com/jonhnsonzz/nihaisha-tianji, github.com/qmzz/ni-haisha-tcm-skill, github.com/xiaojian94xiaojian/nihaixia-tcm-wiki, github.com/Renhuai123/ziwei-doushu
  E. Gitee (~2,8 GB): gitee.com/onehealthy/ebook, gitee.com/zrx1118/traditional-chinese-medicine, gitee.com/nihaixia/hantang-nihaixia
  F. Bài viết trang chính thức hantang.com (~200 MB, ~4.800 bài): https://www.hantang.com/chinese/ch_Articles/ và /chinese/ch_cm/

Video (hỏi riêng; nặng):
  V0. Không tải video (học bằng link Bilibili có sẵn trong corpus mục A)
  V1. Nhân Kỷ từ Internet Archive, chọn từng bộ: Châm cứu renji-zhenjiu20210922 (16,6 GB), Nội Kinh renji2-huangdineijing_20210927 (5,6 GB), Bản Thảo renji-shennongbencaijing (3,6 GB), Thương Hàn renji4-shanghanlun (3,6 GB), Kim Quỹ 4_20210922_202109 (10,1 GB)
  V2. Thiên Kỷ từ Internet Archive: 9_20210926 (31 GB)
  V3. Bilibili bằng yt-dlp, chọn: Nhân Kỷ trọn bộ BV1Eb421Y7Cz (191 phần), Châm cứu phụ đề hiệu đính BV1Eq4EeyEXZ, Thiên Kỷ BV1S94y127Sv; hỏi tôi muốn video hay chỉ âm thanh (nhẹ hơn nhiều)

Cộng tổng dung lượng theo lựa chọn của tôi, so với chỗ trống, báo lại và chờ tôi đồng ý.

BƯỚC 3. TẢI
- Mỗi nguồn một thư mục con. Repo: git clone --depth 1 (đã có thì git pull, không clone lại).
- qhsxzh: tải trang bằng curl có User-Agent trình duyệt, lọc link .pdf, tải từng file; kiểm tra file bắt đầu bằng %PDF.
- hantang.com: wget -r -np -nH -N -e robots=off --wait=0.5 với User-Agent trình duyệt và header Accept: text/html (trang trả 406 nếu thiếu). Tên file là mã Big5, giữ nguyên.
- Internet Archive: ia download MÃ --destdir THƯ_MỤC (tải tiếp được nếu đứt).
- Bilibili: yt-dlp --download-archive da-tai.txt -o "%(playlist_index)03d %(title)s.%(ext)s" URL; chỉ âm thanh thì thêm -x --audio-format m4a. Video chất lượng cao có thể cần --cookies-from-browser (hỏi tôi trước).
- Ghi nhật ký mỗi bước vào logs/ trong kho. Nguồn nào lỗi thì thử lại 1 lần, vẫn lỗi thì ghi lại và đi tiếp.

BƯỚC 4. KIỂM TRA VÀ BÁO CÁO
- Đếm cho mỗi nguồn: dung lượng, số PDF, số file văn bản (.md, .txt), số video.
- Viết CATALOG.md ở gốc kho: nguồn, link, ngày tải, dung lượng, trạng thái (đủ, lỗi, bỏ qua).
- Báo tôi ngắn: đã tải gì, tổng dung lượng, nguồn nào lỗi hoặc bị bỏ qua và vì sao.
- Gợi ý nơi bắt đầu đọc: giáo trình qhsxzh, lời giảng trong hoverfu/NiShiSanJi/人纪文字实录TXT, corpus Renhuai123 (mỗi câu có link Bilibili đúng giây).
