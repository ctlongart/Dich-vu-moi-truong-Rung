<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Dịch vụ môi trường rừng (DVMTR) - Theo dõi địa bàn & Chủ rừng</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
  <style>
    body { font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif; }
  </style>
</head>
<body class="bg-slate-100 text-slate-800">
  <div class="min-h-screen flex flex-col lg:flex-row">
    <!-- Sidebar -->
    <aside class="w-full lg:w-64 bg-emerald-950 text-emerald-50 flex-shrink-0 flex flex-col">
      <div class="p-5 border-b border-emerald-800/70">
        <div class="flex items-center gap-3">
          <div class="w-10 h-10 rounded-xl bg-emerald-600 flex items-center justify-center text-xl font-bold">🌲</div>
          <div>
            <div class="font-bold text-base leading-tight">DVMTR Địa bàn</div>
            <div class="text-xs text-emerald-300">Rừng & Chi trả DVMTR</div>
          </div>
        </div>
      </div>

      <nav class="p-3 space-y-1 flex-1 text-sm">
        <button onclick="switchTab('dashboard')" id="nav-dashboard" class="nav-btn w-full text-left px-3.5 py-2.5 rounded-lg bg-emerald-800 text-white font-medium">
          📊 Tổng quan
        </button>
        <button onclick="switchTab('chu-rung-xa')" id="nav-chu-rung-xa" class="nav-btn w-full text-left px-3.5 py-2.5 rounded-lg hover:bg-emerald-900 text-emerald-100">
          🌳 Chủ rừng & Xã, phường
        </button>
        <button onclick="switchTab('don-vi-su-dung')" id="nav-don-vi-su-dung" class="nav-btn w-full text-left px-3.5 py-2.5 rounded-lg hover:bg-emerald-900 text-emerald-100">
          ⚡ Thủy điện / Nước / Công nghiệp
        </button>
        <button onclick="switchTab('doi-chieu')" id="nav-doi-chieu" class="nav-btn w-full text-left px-3.5 py-2.5 rounded-lg hover:bg-emerald-900 text-emerald-100">
          🔍 Đối chiếu & Nghiệp vụ
        </button>
        <button onclick="switchTab('nhap-lieu')" id="nav-nhap-lieu" class="nav-btn w-full text-left px-3.5 py-2.5 rounded-lg hover:bg-emerald-900 text-emerald-100">
          📥 Cập nhật CSV
        </button>
      </nav>

      <div class="p-4 m-3 rounded-xl bg-emerald-900/70 text-xs text-emerald-200 space-y-1">
        <div class="font-semibold text-white">Thống kê hiện tại</div>
        <div id="sidebarStats">Đang tải...</div>
      </div>
    </aside>

    <!-- Main -->
    <div class="flex-1 flex flex-col min-w-0">
      <header class="bg-white border-b border-slate-200 px-4 lg:px-7 py-3.5 flex flex-wrap items-center justify-between gap-3 sticky top-0 z-20">
        <div>
          <h1 id="page-title" class="text-lg lg:text-xl font-bold text-slate-900">Theo dõi Dịch vụ môi trường rừng (DVMTR)</h1>
          <p id="page-subtitle" class="text-xs text-slate-500">Tổng hợp diện tích, chủ rừng, địa bàn xã/phường và đối chiếu số liệu</p>
        </div>

        <div class="flex flex-wrap items-center gap-2.5">
          <input id="searchInput" oninput="renderAll()" type="text" placeholder="Tìm tên xã, chủ rừng, nhà máy..."
            class="px-3 py-1.5 text-sm border border-slate-300 rounded-lg bg-slate-50 focus:outline-none focus:ring-2 focus:ring-emerald-600 w-56 sm:w-72" />
          <select id="categoryFilter" onchange="renderAll()" class="px-3 py-1.5 text-sm border border-slate-300 rounded-lg bg-white">
            <option value="ALL">Tất cả nhóm</option>
            <option value="CHU_RUNG">Chủ rừng (Tổ chức / Xã / Hộ)</option>
            <option value="XA_PHUONG">Xã, phường báo cáo</option>
            <option value="THUY_DIEN">Thủy điện</option>
            <option value="NUOC_SACH">Nước sạch</option>
            <option value="CONG_NGHIEP">Công nghiệp</option>
          </select>
        </div>
      </header>

      <main class="p-4 lg:p-7 space-y-6 flex-1">
        <!-- TAB 1: DASHBOARD -->
        <section id="tab-dashboard" class="tab-content space-y-6">
          <div class="grid grid-cols-1 sm:grid-cols-2 xl:grid-cols-4 gap-4">
            <div class="bg-white rounded-2xl p-5 border border-slate-200 shadow-sm">
              <div class="text-xs font-medium text-slate-500">Xã, phường báo cáo DVMTR</div>
              <div id="kpi-communes" class="text-2xl font-bold text-emerald-800 mt-1">0</div>
              <div class="text-xs text-slate-500 mt-1">Danh sách xã/phường có diện tích rừng</div>
            </div>
            <div class="bg-white rounded-2xl p-5 border border-slate-200 shadow-sm">
              <div class="text-xs font-medium text-slate-500">Chủ rừng & Điểm rà soát</div>
              <div id="kpi-owners" class="text-2xl font-bold text-slate-900 mt-1">0</div>
              <div class="text-xs text-slate-500 mt-1">Công ty LN, tổ chức, xã, hộ/cộng đồng</div>
            </div>
            <div class="bg-white rounded-2xl p-5 border border-slate-200 shadow-sm">
              <div class="text-xs font-medium text-slate-500">Đơn vị sử dụng DVMTR</div>
              <div id="kpi-units" class="text-2xl font-bold text-sky-700 mt-1">0</div>
              <div class="text-xs text-slate-500 mt-1">Thủy điện, nước sạch, công nghiệp</div>
            </div>
            <div class="bg-white rounded-2xl p-5 border border-slate-200 shadow-sm">
              <div class="text-xs font-medium text-slate-500">Mốc đối chiếu diện tích nổi bật</div>
              <div class="text-lg font-bold text-amber-700 mt-1">487,61 ha / 312,05 ha</div>
              <div class="text-xs text-slate-500 mt-1">Đăk Mar (487,61 ha) • Đăk Rơ Wa (312,05 ha)</div>
            </div>
          </div>

          <div class="grid grid-cols-1 xl:grid-cols-2 gap-6">
            <div class="bg-white rounded-2xl p-5 border border-slate-200 shadow-sm">
              <h2 class="font-bold text-slate-900 mb-3">Diện tích rừng cung ứng DVMTR theo chủ rừng (ha)</h2>
              <canvas id="areaChart" height="180"></canvas>
            </div>
            <div class="bg-white rounded-2xl p-5 border border-slate-200 shadow-sm">
              <h2 class="font-bold text-slate-900 mb-3">Số lượng bản ghi theo nhóm</h2>
              <canvas id="groupChart" height="180"></canvas>
            </div>
          </div>
        </section>

        <!-- TAB 2: CHỦ RỪNG & XÃ, PHƯỜNG -->
        <section id="tab-chu-rung-xa" class="tab-content hidden space-y-5">
          <div class="bg-white rounded-2xl p-5 border border-slate-200 shadow-sm overflow-x-auto">
            <div class="flex flex-wrap items-center justify-between gap-2 mb-3">
              <h2 class="font-bold text-slate-900">Danh sách Chủ rừng & Xã, phường</h2>
              <span id="count-owners" class="text-xs font-semibold px-3 py-1 rounded-full bg-emerald-50 text-emerald-800">0 bản ghi</span>
            </div>
            <table class="w-full text-sm border-collapse">
              <thead>
                <tr class="bg-slate-100 text-slate-700 text-left">
                  <th class="p-3 border-b">Mã / STT</th>
                  <th class="p-3 border-b">Nhóm</th>
                  <th class="p-3 border-b">Tên chủ rừng / Xã, phường</th>
                  <th class="p-3 border-b text-right">DT cung ứng (ha)</th>
                  <th class="p-3 border-b text-right">DT chi trả / Quy đổi (ha)</th>
                  <th class="p-3 border-b text-right">Đơn giá / Mức (đ/ha)</th>
                  <th class="p-3 border-b">Ghi chú</th>
                </tr>
              </thead>
              <tbody id="ownersBody" class="divide-y divide-slate-100"></tbody>
            </table>
          </div>
        </section>

        <!-- TAB 3: ĐƠN VỊ SỬ DỤNG DVMTR -->
        <section id="tab-don-vi-su-dung" class="tab-content hidden space-y-5">
          <div class="bg-white rounded-2xl p-5 border border-slate-200 shadow-sm overflow-x-auto">
            <div class="flex flex-wrap items-center justify-between gap-2 mb-3">
              <h2 class="font-bold text-slate-900">Danh sách Thủy điện, Nước sạch & Công nghiệp</h2>
              <span id="count-units" class="text-xs font-semibold px-3 py-1 rounded-full bg-emerald-50 text-emerald-800">0 bản ghi</span>
            </div>
            <table class="w-full text-sm border-collapse">
              <thead>
                <tr class="bg-slate-100 text-slate-700 text-left">
                  <th class="p-3 border-b">Mã</th>
                  <th class="p-3 border-b">Nhóm</th>
                  <th class="p-3 border-b">Tên đơn vị / Nhà máy</th>
                  <th class="p-3 border-b">Kỳ / Nguồn</th>
                  <th class="p-3 border-b text-right">Số tiền KH/ĐC (đ)</th>
                  <th class="p-3 border-b text-right">KH 2026 (đ)</th>
                  <th class="p-3 border-b">Ghi chú</th>
                </tr>
              </thead>
              <tbody id="unitsBody" class="divide-y divide-slate-100"></tbody>
            </table>
          </div>
        </section>

        <!-- TAB 4: ĐỐI CHIẾU & NGHIỆP VỤ -->
        <section id="tab-doi-chieu" class="tab-content hidden space-y-4">
          <div class="bg-white rounded-2xl p-5 border border-slate-200 shadow-sm space-y-3">
            <h2 class="font-bold text-slate-900">Điểm đối chiếu số liệu & yêu cầu nghiệp vụ cần lưu ý</h2>
            <ul class="space-y-2.5 text-sm text-slate-700 list-disc pl-5">
              <li><strong>Đối chiếu diện tích xã Đăk Mar:</strong> Biểu số 01 và Mục 4 Biểu số 02 ghi 928,27 ha, trong khi Phần 1.3.2 Quy mô của phương án và Báo cáo số 247/BC-UBND ngày 14/10/2025 về diện tích rừng cung ứng DVMTR sau sáp nhập đơn vị hành chính trên địa bàn xã Đăk Mar ghi diện tích đăng ký hưởng DVMTR là <strong>487,61 ha</strong> — cần rà soát lại để thống nhất đồng bộ.</li>
              <li><strong>Rà soát xã Đăk Rơ Wa:</strong> Diện tích rừng cung ứng DVMTR do UBND cấp xã quản lý là <em>Không có</em>; tổng diện tích rừng đủ điều kiện của hộ gia đình, cá nhân, cộng đồng dân cư thôn trên địa bàn xã Đăk Rơ Wa là <strong>312,05 ha</strong> (diện tích quy đổi <strong>272,88 ha</strong>).</li>
              <li><strong>Diễn biến rừng, bản đồ & chồng lấn:</strong> Cập nhật diễn biến rừng theo lô, khoảnh, tiểu khu đến ngày <strong>31/12</strong>, lập bản đồ cung ứng DVMTR hệ tọa độ <strong>VN2000</strong>, thống nhất kết quả cập nhật diễn biến rừng với Hạt Kiểm lâm khu vực, làm rõ diện tích rừng chồng lấn theo Văn bản số 1141/SNNMT-KHTC ngày 30/7/2025, và thực hiện chi trả qua tài khoản ngân hàng / tài khoản cộng đồng theo Nghị định số 156/2018/NĐ-CP và Nghị định số 91/2024/NĐ-CP.</li>
            </ul>
          </div>
        </section>

        <!-- TAB 5: CẬP NHẬT CSV -->
        <section id="tab-nhap-lieu" class="tab-content hidden space-y-5">
          <div class="bg-white rounded-2xl p-5 border border-slate-200 shadow-sm space-y-4">
            <h2 class="font-bold text-slate-900">Nạp thêm dữ liệu Chủ rừng / Xã từ file CSV</h2>
            <p class="text-sm text-slate-600">
              Chọn file <code>.csv</code> có tiêu đề: <code>stt,type,name,area1,area2,val,note</code> (<code>type</code> gồm <code>CHU_RUNG</code> hoặc <code>XA_PHUONG</code>).
            </p>
            <div class="flex flex-wrap gap-3">
              <input type="file" id="csvInput" accept=".csv" onchange="importOwnersCsv(event)"
                class="block text-sm text-slate-700 file:mr-4 file:py-2 file:px-4 file:rounded-lg file:border-0 file:text-sm file:font-semibold file:bg-emerald-50 file:text-emerald-800 hover:file:bg-emerald-100" />
              <button onclick="downloadOwnerTemplate()" class="px-4 py-2 text-sm rounded-lg bg-slate-800 text-white hover:bg-slate-700">
                Tải file CSV mẫu
              </button>
              <button onclick="resetData()" class="px-4 py-2 text-sm rounded-lg border border-rose-300 text-rose-700 hover:bg-rose-50">
                Khôi phục dữ liệu gốc
              </button>
            </div>
            <div id="csvStatus" class="text-sm font-medium text-emerald-700"></div>
          </div>
        </section>
      </main>
    </div>
  </div>

  <script>
    const INITIAL_DATA = {
      ownersAndCommunes: [
        // Điểm đối chiếu & rà soát địa bàn nổi bật
        { stt: "ĐM-1.3.2", type: "CHU_RUNG", name: "Xã Đăk Mar (Phần 1.3.2 Quy mô / BC 247/BC-UBND)", area1: 487.61, area2: 0, val: 0, note: "Cần đối chiếu với số 928,27 ha tại Biểu 01 & Mục 4 Biểu 02" },
        { stt: "ĐRW-3", type: "CHU_RUNG", name: "Xã Đăk Rơ Wa (Hộ gia đình, cá nhân, cộng đồng dân cư thôn)", area1: 312.05, area2: 272.88, val: 0, note: "DT do UBND cấp xã quản lý: Không có" },

        // Chủ rừng tổ chức / Công ty Lâm nghiệp / Doanh nghiệp
        { stt: "1.3.1", type: "CHU_RUNG", name: "Công ty TNHH MTV Lâm nghiệp Ngọc Hồi", area1: 21663.66, area2: 7547.41, val: 927903, note: "Hệ số K = 1" },
        { stt: "1.3.2", type: "CHU_RUNG", name: "Công ty TNHH MTV Lâm nghiệp Kon Plông", area1: 46813.03, area2: 43638.93, val: 1015630, note: "Hệ số K = 1" },
        { stt: "1.3.3", type: "CHU_RUNG", name: "Công ty TNHH MTV Lâm nghiệp Kon Rẫy", area1: 26679.40, area2: 26392.43, val: 953588, note: "Hệ số K = 1" },
        { stt: "1.3.4", type: "CHU_RUNG", name: "Công ty TNHH MTV Lâm nghiệp Đăk Glei", area1: 19672.73, area2: 19672.73, val: 971330, note: "Hệ số K = 1" },
        { stt: "1.3.5", type: "CHU_RUNG", name: "Công ty TNHH MTV Lâm nghiệp Đăk Tô", area1: 23917.27, area2: 23917.27, val: 989742, note: "Hệ số K = 1" },
        { stt: "1.3.6", type: "CHU_RUNG", name: "Công ty TNHH MTV Lâm nghiệp IaHrai", area1: 35417.86, area2: 17441.04, val: 949412, note: "Hệ số K = 1" },
        { stt: "1.3.7", type: "CHU_RUNG", name: "Công ty TNHH MTV Lâm nghiệp Sa Thầy", area1: 22830.46, area2: 9790.04, val: 949412, note: "Hệ số K = 1" },
        { stt: "1.3.8", type: "CHU_RUNG", name: "Cty TNHH MTV Lâm Nghiệp Ba Tô", area1: 5671.87, area2: 1270.76, val: 435006, note: "Hệ số K = 1" },
        { stt: "1.3.9", type: "CHU_RUNG", name: "Cty TNHH MTV Lâm Nghiệp Ba Tơ", area1: 285.96, area2: 0, val: 0, note: "Hệ số K = 1" },
        { stt: "3.2.1", type: "CHU_RUNG", name: "Doanh nghiệp tư nhân Phú Thịnh", area1: 1388.14, area2: 1388.14, val: 1139486, note: "Tổ chức khác" },
        { stt: "3.2.2", type: "CHU_RUNG", name: "Công ty cổ phần Sâm Ngọc Linh Kon Tum", area1: 4416.49, area2: 4416.49, val: 1466202, note: "Tổ chức khác" },
        { stt: "3.2.3", type: "CHU_RUNG", name: "Trung đoàn 24", area1: 247.04, area2: 247.04, val: 957396, note: "Tổ chức khác" },
        { stt: "3.2.4", type: "CHU_RUNG", name: "Trung tâm ươm tạo và hỗ trợ doanh nghiệp khoa học và công nghệ", area1: 19.03, area2: 19.03, val: 1380874, note: "Tổ chức khác" },
        { stt: "3.2.5", type: "CHU_RUNG", name: "Công ty cổ phần VinGin", area1: 2523.30, area2: 2523.30, val: 1135279, note: "Tổ chức khác" },
        { stt: "3.2.6", type: "CHU_RUNG", name: "Trường Cao đẳng công nghiệp và nông lâm Nam bộ", area1: 41.87, area2: 41.87, val: 949412, note: "Tổ chức khác" },
        { stt: "3.2.7", type: "CHU_RUNG", name: "Công ty Cổ phần MDEN", area1: 41.41, area2: 41.41, val: 949412, note: "Tổ chức khác" },

        // Hộ gia đình, cá nhân, cộng đồng theo xã
        { stt: "2.30", type: "CHU_RUNG", name: "Xã Ba Tô (Hộ gia đình, cá nhân + Cộng đồng)", area1: 3343.09, area2: 21.00, val: 435000, note: "37 đối tượng: 23 hộ/cá nhân (60,00 ha); 14 cộng đồng (3.283,09 ha)" },
        { stt: "2.31", type: "CHU_RUNG", name: "Xã Ba Xa (Hộ gia đình, cá nhân + Cộng đồng)", area1: 797.81, area2: 0, val: 0, note: "12 đối tượng: 10 hộ/cá nhân (32,92 ha); 2 cộng đồng (764,89 ha)" },
        { stt: "2.32", type: "CHU_RUNG", name: "Xã Đặng Thùy Trâm (Hộ gia đình, cá nhân + Cộng đồng)", area1: 1529.49, area2: 0, val: 0, note: "13 đối tượng: 4 hộ/cá nhân (2,86 ha); 9 cộng đồng (1.526,63 ha)" },
        { stt: "2.33", type: "CHU_RUNG", name: "Xã Sơn Tây (Hộ gia đình, cá nhân)", area1: 272.07, area2: 74.04, val: 709633, note: "78 đối tượng (72 hộ/cá nhân: 237,72 ha, chi trả 67,77 ha)" },

        // 14 Xã, phường báo cáo diện tích rừng cung ứng DVMTR
        { stt: "XA-01", type: "XA_PHUONG", name: "UBND xã Xốp", area1: 0, area2: 0, val: 0, note: "Xã, phường có diện tích rừng cung ứng DVMTR thực hiện báo cáo" },
        { stt: "XA-02", type: "XA_PHUONG", name: "UBND xã Đăk Tô", area1: 0, area2: 0, val: 0, note: "Xã, phường có diện tích rừng cung ứng DVMTR thực hiện báo cáo" },
        { stt: "XA-03", type: "XA_PHUONG", name: "UBND xã Kon Đào", area1: 0, area2: 0, val: 0, note: "Xã, phường có diện tích rừng cung ứng DVMTR thực hiện báo cáo" },
        { stt: "XA-04", type: "XA_PHUONG", name: "UBND xã Ngọc Tụ", area1: 0, area2: 0, val: 0, note: "Xã, phường có diện tích rừng cung ứng DVMTR thực hiện báo cáo" },
        { stt: "XA-05", type: "XA_PHUONG", name: "UBND xã Rờ Kơi", area1: 0, area2: 0, val: 0, note: "Xã, phường có diện tích rừng cung ứng DVMTR thực hiện báo cáo" },
        { stt: "XA-06", type: "XA_PHUONG", name: "UBND xã Sa Bình", area1: 0, area2: 0, val: 0, note: "Xã, phường có diện tích rừng cung ứng DVMTR thực hiện báo cáo" },
        { stt: "XA-07", type: "XA_PHUONG", name: "UBND xã IaLy", area1: 0, area2: 0, val: 0, note: "Xã, phường có diện tích rừng cung ứng DVMTR thực hiện báo cáo" },
        { stt: "XA-08", type: "XA_PHUONG", name: "UBND xã Đăk Rve", area1: 0, area2: 0, val: 0, note: "Xã, phường có diện tích rừng cung ứng DVMTR thực hiện báo cáo" },
        { stt: "XA-09", type: "XA_PHUONG", name: "UBND xã Măng Đen", area1: 0, area2: 0, val: 0, note: "Xã, phường có diện tích rừng cung ứng DVMTR thực hiện báo cáo" },
        { stt: "XA-10", type: "XA_PHUONG", name: "UBND xã Măng Bút", area1: 0, area2: 0, val: 0, note: "Xã, phường có diện tích rừng cung ứng DVMTR thực hiện báo cáo" },
        { stt: "XA-11", type: "XA_PHUONG", name: "UBND xã Kon Plông", area1: 0, area2: 0, val: 0, note: "Xã, phường có diện tích rừng cung ứng DVMTR thực hiện báo cáo" },
        { stt: "XA-12", type: "XA_PHUONG", name: "UBND xã Đăk Mar", area1: 0, area2: 0, val: 0, note: "Xã, phường có diện tích rừng cung ứng DVMTR thực hiện báo cáo" },
        { stt: "XA-13", type: "XA_PHUONG", name: "UBND xã Đăk Pxi", area1: 0, area2: 0, val: 0, note: "Xã, phường có diện tích rừng cung ứng DVMTR thực hiện báo cáo" },
        { stt: "XA-14", type: "XA_PHUONG", name: "UBND xã Ngọk Réo", area1: 0, area2: 0, val: 0, note: "Xã, phường có diện tích rừng cung ứng DVMTR thực hiện báo cáo" }
      ],
      units: [
        { code: "TD-01", group: "THUY_DIEN", name: "Nhà máy Thủy điện Hà Nang (Thủy điện Thiên Tân)", period: "KH điều chỉnh 2025", amount: 2886633648, amount2026: 0, note: "Mức 36 đ/kWh" },
        { code: "TD-02", group: "THUY_DIEN", name: "Nhà máy Thủy điện Nước Trong", period: "KH điều chỉnh 2025", amount: 4059411804, amount2026: 0, note: "Mức 36 đ/kWh" },
        { code: "TD-03", group: "THUY_DIEN", name: "Nhà máy Thủy điện Sơn Tây (SOVICO Quảng Ngãi)", period: "KH điều chỉnh 2025", amount: 3485322072, amount2026: 0, note: "Mức 36 đ/kWh" },
        { code: "TD-04", group: "THUY_DIEN", name: "Nhà máy Thủy điện ĐakBa (CP Bách Thiên Lộc)", period: "KH điều chỉnh 2025", amount: 6015885048, amount2026: 0, note: "Mức 36 đ/kWh" },
        { code: "TD-05", group: "THUY_DIEN", name: "Nhà máy thủy điện Plei Krông", period: "KH điều chỉnh 2025", amount: 17737840656, amount2026: 0, note: "Thu nội tỉnh" },
        { code: "TD-06", group: "THUY_DIEN", name: "Nhà máy thủy điện Thượng Kon Tum", period: "KH điều chỉnh 2025", amount: 47784566196, amount2026: 0, note: "Thu nội tỉnh" },
        { code: "TD-07", group: "THUY_DIEN", name: "Nhà máy thủy điện Ia Ly", period: "Điều phối 2025", amount: 88433594517, amount2026: 70548677000, note: "Có số liệu KH 2026" },
        { code: "NS-01", group: "NUOC_SACH", name: "Công ty CP Cấp thoát nước và Xây dựng Quảng Ngãi", period: "KH điều chỉnh 2025", amount: 574762032, amount2026: 0, note: "Mức 52 đ/m3" },
        { code: "NS-02", group: "NUOC_SACH", name: "Nhà máy cấp nước Kon Tum (CP Cấp nước Kon Tum)", period: "KH điều chỉnh 2025", amount: 177717748, amount2026: 0, note: "Nước sạch" },
        { code: "CN-01", group: "CONG_NGHIEP", name: "Công ty CP Thép Hòa Phát Dung Quất", period: "KH điều chỉnh 2025", amount: 1359744600, amount2026: 0, note: "Mức 50 đ/m3" },
        { code: "CN-02", group: "CONG_NGHIEP", name: "Công ty TNHH VSIP Quảng Ngãi", period: "KH điều chỉnh 2025", amount: 86250950, amount2026: 116513000, note: "Có số liệu KH 2026" }
      ]
    };

    function loadSavedState() {
      try {
        const raw = localStorage.getItem("dvmtr_diaban_v2");
        if (!raw) return structuredClone(INITIAL_DATA);
        const parsed = JSON.parse(raw);
        if (!Array.isArray(parsed.ownersAndCommunes) || !Array.isArray(parsed.units)) {
          return structuredClone(INITIAL_DATA);
        }
        return parsed;
      } catch {
        return structuredClone(INITIAL_DATA);
      }
    }

    let db = loadSavedState();
    let chartArea, chartGroup;

    const LABEL = {
      CHU_RUNG: "Chủ rừng",
      XA_PHUONG: "Xã / Phường",
      THUY_DIEN: "Thủy điện",
      NUOC_SACH: "Nước sạch",
      CONG_NGHIEP: "Công nghiệp"
    };

    const fmtNum = (n) => new Intl.NumberFormat("vi-VN").format(Math.round(Number(n || 0)));
    const fmtVnd = (n) => fmtNum(n) + " đ";
    const fmtHa = (n) => Number(n || 0) > 0
      ? new Intl.NumberFormat("vi-VN", { minimumFractionDigits: 2, maximumFractionDigits: 2 }).format(Number(n)) + " ha"
      : "—";

    function switchTab(tab) {
      document.querySelectorAll(".tab-content").forEach(el => el.classList.add("hidden"));
      document.getElementById("tab-" + tab).classList.remove("hidden");
      document.querySelectorAll(".nav-btn").forEach(b => {
        b.classList.remove("bg-emerald-800", "text-white", "font-medium");
        b.classList.add("text-emerald-100");
      });
      const active = document.getElementById("nav-" + tab);
      if (active) {
        active.classList.add("bg-emerald-800", "text-white", "font-medium");
        active.classList.remove("text-emerald-100");
      }
    }

    function matchesFilter(text, cat) {
      const q = (document.getElementById("searchInput").value || "").trim().toLowerCase();
      const sel = document.getElementById("categoryFilter").value;
      const okCat = sel === "ALL" || sel === cat;
      const okQ = !q || text.toLowerCase().includes(q);
      return okCat && okQ;
    }

    function renderAll() {
      const communesCnt = db.ownersAndCommunes.filter(x => x.type === "XA_PHUONG").length;
      const ownersCnt = db.ownersAndCommunes.filter(x => x.type === "CHU_RUNG").length;
      const unitsCnt = db.units.length;

      document.getElementById("kpi-communes").textContent = communesCnt;
      document.getElementById("kpi-owners").textContent = ownersCnt;
      document.getElementById("kpi-units").textContent = unitsCnt;
      document.getElementById("sidebarStats").innerHTML = `
        • Xã, phường: ${communesCnt} dòng<br/>
        • Chủ rừng: ${ownersCnt} dòng<br/>
        • Đơn vị sử dụng: ${unitsCnt} dòng
      `;

      const filteredOwners = db.ownersAndCommunes.filter(o =>
        matchesFilter(`${o.stt} ${o.name} ${o.note}`, o.type)
      );
      const ownersBody = document.getElementById("ownersBody");
      ownersBody.innerHTML = "";
      filteredOwners.forEach(o => {
        ownersBody.innerHTML += `
          <tr>
            <td class="p-3 font-mono text-xs">${o.stt}</td>
            <td class="p-3"><span class="px-2 py-0.5 rounded-full text-xs font-medium bg-emerald-50 text-emerald-800">${LABEL[o.type] || o.type}</span></td>
            <td class="p-3 font-medium text-slate-900">${o.name}</td>
            <td class="p-3 text-right">${fmtHa(o.area1)}</td>
            <td class="p-3 text-right">${fmtHa(o.area2)}</td>
            <td class="p-3 text-right font-semibold">${Number(o.val) > 0 ? fmtNum(o.val) + " đ/ha" : "—"}</td>
            <td class="p-3 text-xs text-slate-500">${o.note || ""}</td>
          </tr>`;
      });
      document.getElementById("count-owners").textContent = `${filteredOwners.length} bản ghi`;

      const filteredUnits = db.units.filter(u =>
        matchesFilter(`${u.code} ${u.name} ${u.period} ${u.note}`, u.group)
      );
      const unitsBody = document.getElementById("unitsBody");
      unitsBody.innerHTML = "";
      filteredUnits.forEach(u => {
        unitsBody.innerHTML += `
          <tr>
            <td class="p-3 font-mono text-xs text-slate-600">${u.code}</td>
            <td class="p-3"><span class="px-2 py-0.5 rounded-full text-xs font-medium bg-slate-100 text-slate-800">${LABEL[u.group] || u.group}</span></td>
            <td class="p-3 font-medium text-slate-900">${u.name}</td>
            <td class="p-3 text-xs text-slate-600">${u.period}</td>
            <td class="p-3 text-right font-semibold text-emerald-800">${fmtVnd(u.amount)}</td>
            <td class="p-3 text-right">${Number(u.amount2026) > 0 ? fmtVnd(u.amount2026) : "—"}</td>
            <td class="p-3 text-xs text-slate-500">${u.note || ""}</td>
          </tr>`;
      });
      document.getElementById("count-units").textContent = `${filteredUnits.length} bản ghi`;

      drawCharts(communesCnt, ownersCnt, unitsCnt);
    }

    function drawCharts(communesCnt, ownersCnt, unitsCnt) {
      const topArea = [...db.ownersAndCommunes]
        .filter(x => Number(x.area1 || 0) > 0)
        .sort((a, b) => Number(b.area1) - Number(a.area1))
        .slice(0, 6);

      const ctx1 = document.getElementById("areaChart").getContext("2d");
      if (chartArea) chartArea.destroy();
      chartArea = new Chart(ctx1, {
        type: "bar",
        data: {
          labels: topArea.map(x => x.name.replace(/^Công ty TNHH MTV Lâm nghiệp\s+/i, "LN ").slice(0, 22)),
          datasets: [{
            label: "Diện tích cung ứng (ha)",
            data: topArea.map(x => Number(x.area1)),
            backgroundColor: "#059669"
          }]
        },
        options: { responsive: true }
      });

      const ctx2 = document.getElementById("groupChart").getContext("2d");
      if (chartGroup) chartGroup.destroy();
      chartGroup = new Chart(ctx2, {
        type: "doughnut",
        data: {
          labels: ["Chủ rừng", "Xã / Phường", "Đơn vị sử dụng"],
          datasets: [{
            data: [ownersCnt, communesCnt, unitsCnt],
            backgroundColor: ["#065f46", "#0284c7", "#d97706"]
          }]
        },
        options: { responsive: true }
      });
    }

    function importOwnersCsv(ev) {
      const file = ev.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = function(e) {
        const lines = String(e.target.result || "").split(/\r?\n/).filter(l => l.trim());
        const added = lines.slice(1).map((line, idx) => {
          const [stt, type, name, area1, area2, val, note] = line.split(",");
          const cleanType = (type || "CHU_RUNG").trim().toUpperCase();
          return {
            stt: (stt || "CSV-" + (idx + 1)).trim(),
            type: cleanType === "XA_PHUONG" ? "XA_PHUONG" : "CHU_RUNG",
            name: (name || "").trim(),
            area1: Number.isFinite(Number(area1)) ? Number(area1) : 0,
            area2: Number.isFinite(Number(area2)) ? Number(area2) : 0,
            val: Number.isFinite(Number(val)) ? Number(val) : 0,
            note: (note || "").trim()
          };
        }).filter(r => r.name);

        const statusEl = document.getElementById("csvStatus");
        if (added.length) {
          db.ownersAndCommunes = [...added, ...db.ownersAndCommunes];
          localStorage.setItem("dvmtr_diaban_v2", JSON.stringify(db));
          statusEl.textContent = `Đã cập nhật thêm ${added.length} dòng từ file ${file.name}.`;
          renderAll();
        } else {
          statusEl.textContent = "Không tìm thấy dòng dữ liệu hợp lệ trong file CSV.";
        }
      };
      reader.readAsText(file, "UTF-8");
    }

    function downloadOwnerTemplate() {
      const sample = [
        "stt,type,name,area1,area2,val,note",
        "ĐM-01,CHU_RUNG,Xã Đăk Mar,487.61,0,0,Diện tích đăng ký hưởng DVMTR"
      ].join("\n");
      const blob = new Blob(["\uFEFF" + sample], { type: "text/csv;charset=utf-8;" });
      const url = URL.createObjectURL(blob);
      const a = document.createElement("a");
      a.href = url;
      a.download = "mau_chu_rung_xa.csv";
      a.click();
      URL.revokeObjectURL(url);
    }

    function resetData() {
      localStorage.removeItem("dvmtr_diaban_v2");
      db = structuredClone(INITIAL_DATA);
      document.getElementById("csvStatus").textContent = "Đã khôi phục dữ liệu gốc.";
      renderAll();
    }

    renderAll();
  </script>
</body>
</html>
