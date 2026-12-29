<!doctype html>
<html lang="vi">
  <head>
    <meta charset="UTF-8" />
    <meta
      name="viewport"
      content="width=device-width,initial-scale=1,maximum-scale=1,viewport-fit=cover"
    />
    <meta name="theme-color" content="#090b10" />
    <meta name="apple-mobile-web-app-capable" content="yes" />
    <meta
      name="apple-mobile-web-app-status-bar-style"
      content="black-translucent"
    />
    <title>OTVGroup · CapCut ID Library</title>
    <style>
      :root {
        color-scheme: dark;
        --bg: #090b10;
        --panel: #11151d;
        --panel2: #171d28;
        --line: #283140;
        --text: #eef2f8;
        --muted: #9aa6b7;
        --accent: #8db7ff;
        --danger: #ff7777;
        --ok: #79d6a3;
        --warn: #f5c56b;
        --nav-h: 62px;
      }
      * {
        box-sizing: border-box;
        -webkit-tap-highlight-color: transparent;
      }
      body {
        margin: 0;
        background: var(--bg);
        color: var(--text);
        font:
          15px/1.5 system-ui,
          -apple-system,
          Segoe UI,
          Roboto,
          sans-serif;
      }
      button,
      input,
      select,
      textarea {
        font: inherit;
      }
      button {
        cursor: pointer;
        border: 1px solid var(--line);
        background: var(--panel2);
        color: var(--text);
        padding: 9px 14px;
        border-radius: 10px;
        display: inline-flex;
        align-items: center;
        justify-content: center;
        gap: 6px;
        font-weight: 500;
      }
      button.primary {
        background: #315b9b;
        border-color: #4778bd;
        color: #fff;
      }
      button.danger {
        color: #ff9a9a;
        background: #26181c;
        border-color: #4f2830;
      }
      button:active {
        transform: scale(0.98);
      }
      button:disabled {
        opacity: 0.5;
        cursor: not-allowed;
        transform: none;
      }
      input,
      select,
      textarea {
        width: 100%;
        background: #0c1017;
        color: var(--text);
        border: 1px solid var(--line);
        border-radius: 9px;
        padding: 10px 11px;
        outline: none;
      }
      input:focus,
      select:focus,
      textarea:focus {
        border-color: #6799e5;
      }
      textarea {
        min-height: 0;
        resize: vertical;
      }
      .wrap {
        max-width: 1160px;
        margin: auto;
        padding: 24px 16px 50px;
      }

      /* Header */
      header.top {
        display: flex;
        justify-content: space-between;
        gap: 14px;
        align-items: center;
        margin-bottom: 18px;
      }
      .brand {
        display: flex;
        gap: 12px;
        align-items: center;
        min-width: 0;
      }
      .logo {
        width: 42px;
        height: 42px;
        border-radius: 12px;
        background: linear-gradient(135deg, #dce9ff, #547db8);
        color: #101725;
        display: grid;
        place-items: center;
        font-weight: 900;
        flex-shrink: 0;
      }
      .h1 {
        font-size: 24px;
        font-weight: 750;
        letter-spacing: -0.02em;
        white-space: nowrap;
        overflow: hidden;
        text-overflow: ellipsis;
      }
      .sub,
      .meta {
        color: var(--muted);
        font-size: 12px;
      }
      .status {
        display: flex;
        align-items: center;
        gap: 6px;
        font-size: 12px;
        color: var(--muted);
        padding: 7px 11px;
        border: 1px solid var(--line);
        border-radius: 99px;
        white-space: nowrap;
        flex-shrink: 0;
      }
      .status::before {
        content: "";
        width: 7px;
        height: 7px;
        border-radius: 50%;
        background: var(--warn);
      }
      .status.ok::before {
        background: var(--ok);
      }
      .status.err::before {
        background: var(--danger);
      }

      /* Desktop tabs & hidden mobile bottom nav */
      nav.tabs {
        display: flex;
        gap: 8px;
        flex-wrap: wrap;
        margin: 16px 0;
      }
      nav.tabs .tab.active {
        background: #233a5d;
        border-color: #527db9;
      }
      nav.bottom {
        display: none;
      }

      /* Layout & panels */
      .page {
        display: none;
      }
      .page.active {
        display: block;
      }
      .panel {
        background: var(--panel);
        border: 1px solid var(--line);
        border-radius: 14px;
        padding: 18px;
        margin-bottom: 14px;
      }
      .panel h2 {
        font-size: 17px;
        margin: 0 0 12px;
      }
      .grid {
        display: grid;
        grid-template-columns: repeat(2, minmax(0, 1fr));
        gap: 12px;
      }
      .field label {
        display: block;
        color: #c6cfdd;
        font-size: 13px;
        margin-bottom: 5px;
      }
      .field.full {
        grid-column: 1/-1;
      }
      .row {
        display: flex;
        gap: 8px;
      }
      .row input {
        flex: 1;
        min-width: 0;
      }
      .row button {
        white-space: nowrap;
        flex-shrink: 0;
      }
      .actions {
        display: flex;
        gap: 8px;
        flex-wrap: wrap;
        margin-top: 14px;
      }
      .toolbar {
        display: grid;
        grid-template-columns: 2fr 1fr 1fr 1fr;
        gap: 9px;
        margin: 12px 0;
      }
      .lib-head {
        display: flex;
        justify-content: space-between;
        align-items: center;
        gap: 10px;
        flex-wrap: wrap;
      }
      .lib-head .actions {
        margin: 0;
      }

      /* Cards */
      .cards {
        display: grid;
        grid-template-columns: repeat(auto-fill, minmax(275px, 1fr));
        gap: 12px;
      }
      .item {
        background: var(--panel);
        border: 1px solid var(--line);
        border-radius: 13px;
        padding: 15px;
        min-width: 0;
      }
      .itemtop {
        display: flex;
        justify-content: space-between;
        gap: 8px;
        align-items: center;
        flex-wrap: wrap;
      }
      .id {
        font:
          13px ui-monospace,
          monospace;
        color: #9fb9e2;
        overflow-wrap: anywhere;
        margin-top: 10px;
        font-weight: 600;
      }
      .songs {
        color: #c1c9d5;
        font-size: 13px;
        margin: 10px 0;
        white-space: pre-line;
        max-height: 110px;
        overflow: auto;
        background: #0c1017;
        border: 1px solid #1e2633;
        border-radius: 8px;
        padding: 8px 10px;
      }
      .itemactions {
        display: flex;
        gap: 7px;
        flex-wrap: wrap;
        margin-top: 12px;
      }
      .itemactions button {
        padding: 7px 10px;
        font-size: 12.5px;
      }
      .pill,
      .badge-live,
      .badge-dead,
      .badge-unknown {
        font-size: 11px;
        padding: 3px 8px;
        border-radius: 99px;
        white-space: nowrap;
      }
      .pill {
        border: 1px solid #3b4a60;
        color: #b9d1f5;
      }
      .badge-live {
        background: #12271e;
        color: var(--ok);
        border: 1px solid #26543e;
      }
      .badge-dead {
        background: #301a1d;
        color: #ff9a9a;
        border: 1px solid #632f35;
      }
      .badge-unknown {
        background: #2b2415;
        color: var(--warn);
        border: 1px solid #5c4b26;
      }
      .statrow {
        display: flex;
        gap: 8px;
        flex-wrap: wrap;
        margin-top: 10px;
      }
      .stat {
        background: var(--panel2);
        border: 1px solid var(--line);
        border-radius: 9px;
        padding: 7px 11px;
        font-size: 13px;
        white-space: nowrap;
      }
      .stat b {
        margin-right: 4px;
        color: var(--accent);
      }
      .notice {
        padding: 10px 13px;
        border-radius: 9px;
        background: #172333;
        color: #c7d9f3;
        font-size: 13px;
        margin-top: 10px;
        word-break: break-word;
      }
      .notice.good {
        background: #12271e;
        color: #a8e8c1;
      }
      .notice.bad {
        background: #301a1d;
        color: #ffb3b3;
      }
      .notice.warn {
        background: #2b2415;
        color: var(--warn);
      }
      .empty {
        padding: 32px;
        text-align: center;
        color: var(--muted);
        border: 1px dashed var(--line);
        border-radius: 12px;
        grid-column: 1/-1;
      }
      .hidden {
        display: none !important;
      }

      /* Mobile Layout (<= 760px) */
      @media (max-width: 760px) {
        body {
          padding-bottom: calc(
            var(--nav-h) + env(safe-area-inset-bottom, 12px)
          );
        }
        .wrap {
          padding: 0 12px 20px;
        }
        header.top {
          position: sticky;
          top: 0;
          z-index: 20;
          margin: 0 -12px 12px;
          padding: 11px 14px;
          background: rgba(9, 11, 16, 0.9);
          backdrop-filter: blur(12px);
          border-bottom: 1px solid var(--line);
        }
        .logo {
          width: 34px;
          height: 34px;
          font-size: 13px;
        }
        .h1 {
          font-size: 17px;
        }
        .sub {
          display: none;
        }
        .status {
          font-size: 11px;
          padding: 5px 9px;
        }
        nav.tabs {
          display: none;
        }
        nav.bottom {
          position: fixed;
          bottom: 0;
          left: 0;
          right: 0;
          z-index: 30;
          display: grid;
          grid-template-columns: repeat(3, 1fr);
          background: rgba(12, 16, 23, 0.94);
          backdrop-filter: blur(14px);
          border-top: 1px solid var(--line);
          padding-bottom: env(safe-area-inset-bottom, 0px);
        }
        nav.bottom button {
          background: none;
          border: 0;
          border-radius: 0;
          min-height: var(--nav-h);
          flex-direction: column;
          gap: 4px;
          font-size: 11.5px;
          color: var(--muted);
          padding: 8px 4px;
          font-weight: 600;
        }
        nav.bottom button .ico {
          font-size: 19px;
          line-height: 1;
        }
        nav.bottom button.active {
          color: var(--accent);
        }
        .panel {
          padding: 14px;
          margin-bottom: 12px;
        }
        .grid {
          grid-template-columns: 1fr;
          gap: 11px;
        }
        input,
        select,
        textarea {
          font-size: 16px;
          padding: 11px 12px;
        }
        button {
          min-height: 44px;
          font-size: 14.5px;
        }
        .actions button {
          flex: 1;
        }
        #cancelEdit {
          flex: 1 1 100%;
        }
        .lib-head {
          flex-direction: column;
          align-items: stretch;
        }
        .lib-head .actions {
          display: grid;
          grid-template-columns: 1fr 1fr;
        }
        .toolbar {
          grid-template-columns: 1fr 1fr;
        }
        .toolbar .wide {
          grid-column: 1/-1;
        }
        .statrow {
          flex-wrap: nowrap;
          overflow-x: auto;
          padding-bottom: 2px;
          scrollbar-width: none;
        }
        .statrow::-webkit-scrollbar {
          display: none;
        }
        .cards {
          grid-template-columns: 1fr;
        }
        .itemactions {
          display: grid;
          grid-template-columns: 1fr 1fr 1fr;
        }
        .itemactions button {
          min-height: 40px;
          font-size: 13px;
        }
      }
    </style>
  </head>
  <body>
    <div class="wrap">
      <header class="top">
        <div class="brand">
          <div class="logo">OTV</div>
          <div>
            <div class="h1">CapCut ID Library</div>
            <div class="sub">OTVGroup · Quản lý ID mẫu CapCut</div>
          </div>
        </div>
        <div class="status" id="connectionStatus">Chưa kết nối Drive</div>
      </header>

      <!-- Desktop Navigation -->
      <nav class="tabs">
        <button class="tab active" data-tab="save">＋ Lưu mẫu</button>
        <button class="tab" data-tab="library">
          Kho mẫu (<span class="tab-count">0</span>)
        </button>
        <button class="tab" data-tab="settings">Drive & Sao lưu</button>
      </nav>

      <!-- TAB 1: LƯU MẪU -->
      <section class="page active" id="page-save">
        <div class="panel">
          <h2 id="formTitle">Thông tin mẫu CapCut</h2>
          <form id="recordForm">
            <div class="grid">
              <div class="field">
                <label for="templateId">ID mẫu CapCut *</label>
                <div class="row">
                  <input
                    id="templateId"
                    required
                    inputmode="numeric"
                    placeholder="7724333513515846932"
                  />
                  <button type="button" id="checkFormBtn">Kiểm tra</button>
                </div>
                <div id="checkFormResult"></div>
              </div>
              <div class="field">
                <label for="category">Phân loại *</label>
                <select id="category"></select>
              </div>

              <div class="field">
                <label for="templateUrl">Đường dẫn mẫu</label>
                <input
                  id="templateUrl"
                  type="url"
                  placeholder="https://www.capcut.com/template-detail/..."
                />
              </div>
              <div class="field">
                <label for="collectedAt">Ngày thu thập</label>
                <input id="collectedAt" type="date" />
              </div>

              <div class="field full">
                <label for="songs">Bài hát (mỗi dòng 1 bài)</label>
                <textarea
                  id="songs"
                  rows="2"
                  placeholder="Bài hát 1&#10;Bài hát 2"
                ></textarea>
              </div>
              <div class="field full">
                <label for="notes">Ghi chú</label>
                <textarea id="notes" rows="2"></textarea>
              </div>
            </div>
            <div class="actions">
              <button class="primary" type="submit" id="saveButton">
                Lưu mẫu
              </button>
              <button type="button" id="resetButton">Làm mới</button>
              <button type="button" id="cancelEdit" class="hidden">
                Hủy sửa
              </button>
            </div>
            <div id="formMessage"></div>
          </form>
        </div>
      </section>

      <!-- TAB 2: KHO MẪU -->
      <section class="page" id="page-library">
        <div class="panel">
          <div class="lib-head">
            <h2 style="margin: 0">Danh sách mẫu</h2>
            <div class="actions">
              <button id="checkAllButton">✓ Kiểm tra tất cả</button>
              <button id="refreshButton">↻ Tải lại Drive</button>
            </div>
          </div>
          <div class="toolbar">
            <input
              class="wide"
              id="searchInput"
              placeholder="Tìm bài hát, ID, ghi chú..."
            />
            <select id="filterCategory"></select>
            <select id="sortMode">
              <option value="song">Bài hát A–Z</option>
              <option value="track">Track List trước</option>
              <option value="date">Mới nhất</option>
              <option value="id">ID A–Z</option>
            </select>
            <select id="sortSongMode">
              <option value="first">Bài đầu tiên</option>
              <option value="all">Mọi bài hát</option>
            </select>
          </div>
          <div class="statrow">
            <div class="stat"><b id="totalCount">0</b> mẫu</div>
            <div class="stat"><b id="trackCount">0</b> Track List</div>
            <div class="stat"><b id="songCount">0</b> bài hát</div>
            <div class="stat"><b id="liveCount">0</b> sống</div>
          </div>
          <div id="batchCheckMessage"></div>
        </div>
        <div id="cards" class="cards"></div>
      </section>

      <!-- TAB 3: DRIVE & SAO LƯU -->
      <section class="page" id="page-settings">
        <div class="grid">
          <div class="panel">
            <h2>Google Drive</h2>
            <div class="actions">
              <button class="primary" id="connectButton">
                Kiểm tra kết nối
              </button>
              <button id="syncButton">↑ Đồng bộ lên Drive</button>
              <button id="loadDriveButton">↓ Đọc từ Drive</button>
            </div>
            <div id="driveMessage"></div>
          </div>
          <div class="panel">
            <h2>Sao lưu JSON</h2>
            <div class="actions">
              <button id="exportButton">Xuất JSON</button>
              <input
                type="file"
                id="importFile"
                accept=".json,application/json"
                class="hidden"
              />
              <button type="button" id="importButton">Nhập JSON</button>
            </div>
            <div id="backupMessage"></div>
          </div>
        </div>
      </section>
    </div>

    <!-- Mobile Bottom Navigation -->
    <nav class="bottom">
      <button class="active" data-tab="save">
        <span class="ico">＋</span><span>Lưu mẫu</span>
      </button>
      <button data-tab="library">
        <span class="ico">☰</span
        ><span>Kho (<span class="tab-count">0</span>)</span>
      </button>
      <button data-tab="settings">
        <span class="ico">☁</span><span>Drive</span>
      </button>
    </nav>

    <script>
      (() => {
        "use strict";
        const $ = (id) => document.getElementById(id);
        const DB_KEY = "otv_capcut_drive_local_v1";
        const DRIVE_ENDPOINT =
          "https://script.google.com/macros/s/AKfycbyL3MZJeWOWDq7yVwV5eUa_xEXu7E12Hie-iYua9d2To0BHpjNE1RdwTM3EtL3Wnc_w/exec";
        const DRIVE_FILE = "OTVGroup_CapCut_ID_Library.json";
        const TRACK_CATEGORIES = [
          "No.01 Manifest Yêu Đời",
          "No.02 Đám Cưới Miền Tây",
          "No.03 Chill Miền Tây",
          "No.04 Nhạc Trung",
          "No.05 Vu Lan Báo Hiếu",
          "No.06 Instrumental",
          "No.07 Manifest Love",
          "No.08 Tình Drill",
          "No.09 Mega Mix",
          "No.10 Rewind",
        ];
        const OTHER_CATEGORIES = [
          "Số 0-9",
          "TRUNG QUỐC",
          "US - UK",
          "INTERNATIONAL",
          "MASHUP",
          "DEMO & Khác",
        ];
        const VALID_CATEGORIES = [
          "Thường A-Z",
          ...TRACK_CATEGORIES,
          ...OTHER_CATEGORIES,
        ];

        let records = [],
          editingId = null,
          statusMap = new Map(),
          batchBusy = false;

        const norm = (s) =>
          (s || "")
            .toString()
            .normalize("NFD")
            .replace(/[\u0300-\u036f]/g, "")
            .replace(/đ/g, "d")
            .replace(/Đ/g, "D")
            .toLowerCase();
        const esc = (s) =>
          String(s ?? "").replace(
            /[&<>"']/g,
            (c) =>
              ({
                "&": "&amp;",
                "<": "&lt;",
                ">": "&gt;",
                '"': "&quot;",
                "'": "&#39;",
              })[c],
          );
        const today = () => new Date().toISOString().slice(0, 10);
        const msg = (id, text, type = "") =>
          ($(id).innerHTML = text
            ? `<div class="notice ${type}">${esc(text)}</div>`
            : "");

        const catOpts =
          `<option value="Thường A-Z">Thường A-Z</option>` +
          `<optgroup label="Track List">${TRACK_CATEGORIES.map((t) => `<option value="${esc(t)}">${esc(t)}</option>`).join("")}</optgroup>` +
          `<optgroup label="Khác">${OTHER_CATEGORIES.map((t) => `<option value="${esc(t)}">${esc(t)}</option>`).join("")}</optgroup>`;
        $("category").innerHTML = catOpts;
        $("filterCategory").innerHTML =
          `<option value="">Tất cả loại</option>` + catOpts;

        const setConn = (state, text) => {
          const el = $("connectionStatus");
          el.className = "status" + (state ? " " + state : "");
          el.textContent = text;
        };

        const clean = (r) => {
          let category = String(r.category || "Thường A-Z").trim();
          if (category === "Thường") category = "Thường A-Z";
          if (category === "Track List" && r.trackListName) {
            const found = TRACK_CATEGORIES.find((v) =>
              norm(v).endsWith(norm(r.trackListName)),
            );
            category = found || "Thường A-Z";
          }
          if (!VALID_CATEGORIES.includes(category)) category = "Thường A-Z";
          const out = {
            id: String(r.id ?? "").trim(),
            category,
            songs: Array.isArray(r.songs)
              ? r.songs.map((v) => String(v).trim()).filter(Boolean)
              : [],
          };
          ["url", "collectedAt", "notes"].forEach((k) => {
            if (r[k] != null && String(r[k]).trim())
              out[k] = String(r[k]).trim();
          });
          return out;
        };

        const loadLocal = () => {
          try {
            const d = JSON.parse(localStorage.getItem(DB_KEY) || "null");
            records = (Array.isArray(d) ? d : d?.records || [])
              .filter((r) => r && r.id != null)
              .map(clean);
          } catch {
            records = [];
          }
        };
        const saveLocal = () =>
          localStorage.setItem(
            DB_KEY,
            JSON.stringify({ version: 3, records: records.map(clean) }),
          );
        const switchTab = (name) => {
          document
            .querySelectorAll("[data-tab]")
            .forEach((b) =>
              b.classList.toggle("active", b.dataset.tab === name),
            );
          document
            .querySelectorAll(".page")
            .forEach((p) =>
              p.classList.toggle("active", p.id === "page-" + name),
            );
          window.scrollTo({ top: 0, behavior: "instant" });
          if (name === "library") render();
        };
        document
          .querySelectorAll("[data-tab]")
          .forEach((b) => (b.onclick = () => switchTab(b.dataset.tab)));

        function jsonp(url) {
          return new Promise((res, rej) => {
            const cb =
              "otv_" + Date.now() + "_" + Math.floor(Math.random() * 1e6);
            const s = document.createElement("script");
            const t = setTimeout(
              () => done(new Error("Hết thời gian chờ Apps Script")),
              20000,
            );
            const done = (e, d) => {
              clearTimeout(t);
              delete window[cb];
              s.remove();
              e ? rej(e) : res(d);
            };
            window[cb] = (d) => done(null, d);
            s.onerror = () =>
              done(new Error("Không tải được phản hồi từ Apps Script"));
            url.searchParams.set("callback", cb);
            url.searchParams.set("_", Date.now());
            s.src = url.toString();
            document.head.appendChild(s);
          });
        }

        async function callDrive(action, payload = {}) {
          const url = new URL(DRIVE_ENDPOINT);
          url.searchParams.set("action", action);
          url.searchParams.set("fileName", DRIVE_FILE);
          if (action === "ping" || action === "load") return jsonp(url);
          await fetch(url.toString(), {
            method: "POST",
            mode: "no-cors",
            headers: { "Content-Type": "text/plain;charset=utf-8" },
            body: JSON.stringify(payload),
          });
          const want = (payload.records || [])
            .map((r) => String(r.id))
            .sort()
            .join(",");
          for (let i = 0; i < 3; i++) {
            await new Promise((r) => setTimeout(r, 1500));
            const cu = new URL(DRIVE_ENDPOINT);
            cu.searchParams.set("action", "load");
            cu.searchParams.set("fileName", DRIVE_FILE);
            const c = await jsonp(cu);
            if (
              c?.ok &&
              Array.isArray(c.records) &&
              c.records
                .map((r) => String(r.id))
                .sort()
                .join(",") === want
            )
              return { ok: true, count: c.records.length };
          }
          throw new Error(
            "Dữ liệu trên Drive chưa cập nhật. Kiểm tra lại Deploy (New version).",
          );
        }

        async function checkStatus(id) {
          const url = new URL(DRIVE_ENDPOINT);
          url.searchParams.set("action", "check");
          url.searchParams.set("id", String(id).trim());
          try {
            const r = await jsonp(url);
            if (!r.ok) throw new Error(r.error || "Lỗi kiểm tra");
            statusMap.set(String(id), r);
            return r;
          } catch (e) {
            const err = {
              status: "error",
              message: e.message || "Không thể kiểm tra",
            };
            statusMap.set(String(id), err);
            return err;
          }
        }

        function resetForm() {
          $("recordForm").reset();
          $("templateId").readOnly = false;
          $("collectedAt").value = today();
          $("category").value = "Thường A-Z";
          editingId = null;
          $("formTitle").textContent = "Thông tin mẫu CapCut";
          $("saveButton").textContent = "Lưu mẫu";
          $("cancelEdit").classList.add("hidden");
          msg("formMessage", "");
          msg("checkFormResult", "");
        }

        $("checkFormBtn").onclick = async () => {
          const id = $("templateId").value.trim();
          if (!id)
            return msg("checkFormResult", "Nhập ID trước khi kiểm tra.", "bad");
          $("checkFormBtn").disabled = true;
          $("checkFormBtn").textContent = "...";
          const r = await checkStatus(id);
          $("checkFormBtn").disabled = false;
          $("checkFormBtn").textContent = "Kiểm tra";
          msg(
            "checkFormResult",
            r.message,
            r.status === "live" ? "good" : r.status === "dead" ? "bad" : "warn",
          );
        };

        $("recordForm").onsubmit = (e) => {
          e.preventDefault();
          const r = clean({
            id: $("templateId").value,
            url: $("templateUrl").value,
            category: $("category").value,
            songs: $("songs").value.split(/\r?\n/),
            collectedAt: $("collectedAt").value,
            notes: $("notes").value,
          });
          if (!/^\d+$/.test(r.id))
            return msg("formMessage", "ID nên chỉ gồm chữ số.", "bad");
          const exists = records.find((x) => x.id === r.id);
          if (
            exists &&
            editingId !== r.id &&
            !confirm("ID đã tồn tại. Cập nhật?")
          )
            return;
          const item = { ...r, updatedAt: new Date().toISOString() };
          records = exists
            ? records.map((x) => (x.id === r.id ? item : x))
            : [...records, item];
          saveLocal();
          resetForm();
          render();
          msg(
            "formMessage",
            "Đã lưu vào máy. Vào tab Drive để đồng bộ lâu dài.",
            "good",
          );
        };
        $("resetButton").onclick = resetForm;
        $("cancelEdit").onclick = resetForm;

        function editRecord(id) {
          const r = records.find((x) => x.id === id);
          if (!r) return;
          editingId = id;
          $("templateId").value = r.id;
          $("templateId").readOnly = true;
          $("templateUrl").value = r.url || "";
          $("category").value = r.category;
          $("songs").value = (r.songs || []).join("\n");
          $("collectedAt").value = r.collectedAt || "";
          $("notes").value = r.notes || "";
          $("formTitle").textContent = "Chỉnh sửa mẫu";
          $("saveButton").textContent = "Cập nhật";
          $("cancelEdit").classList.remove("hidden");
          msg("checkFormResult", "");
          switchTab("save");
        }

        function getList() {
          const q = norm($("searchInput").value),
            cat = $("filterCategory").value,
            sort = $("sortMode").value,
            sm = $("sortSongMode").value;
          const key = (r) =>
            norm(
              sm === "all"
                ? (r.songs || []).join(" ")
                : (r.songs || [])[0] || r.id || "",
            );
          return records
            .filter(
              (r) =>
                (!cat || r.category === cat) &&
                norm(
                  [r.id, (r.songs || []).join(" "), r.notes].join(" "),
                ).includes(q),
            )
            .sort((a, b) =>
              sort === "date"
                ? (b.collectedAt || "").localeCompare(a.collectedAt || "")
                : sort === "id"
                  ? a.id.localeCompare(b.id)
                  : sort === "track"
                    ? Number(TRACK_CATEGORIES.includes(b.category)) -
                        Number(TRACK_CATEGORIES.includes(a.category)) ||
                      a.category.localeCompare(b.category, "vi") ||
                      key(a).localeCompare(key(b), "vi")
                    : key(a).localeCompare(key(b), "vi"),
            );
        }

        const badge = (id) => {
          const s = statusMap.get(String(id));
          if (!s) return "";
          const cls =
            s.status === "live"
              ? "badge-live"
              : s.status === "dead"
                ? "badge-dead"
                : "badge-unknown";
          const lbl =
            s.status === "live"
              ? "✓ Sống"
              : s.status === "dead"
                ? "✕ Chết"
                : "? Xem lại";
          return `<span class="${cls}" title="${esc(s.message)}">${lbl}</span>`;
        };

        function render() {
          const list = getList();
          $("cards").innerHTML = list.length
            ? list
                .map(
                  (r) => `
    <article class="item">
      <div class="itemtop"><span class="pill">${esc(r.category)}</span><div style="display:flex;gap:6px;align-items:center">${badge(r.id)}<span class="meta">${esc(r.collectedAt || "")}</span></div></div>
      <div class="id">ID: ${esc(r.id)}</div>
      <div class="songs">${esc((r.songs || []).join("\n") || "Chưa có bài hát")}</div>
      ${r.notes ? `<div class="meta" style="margin-bottom:6px">${esc(r.notes)}</div>` : ""}
      <div class="meta"><a href="${esc(r.url || "https://www.capcut.com/template-detail/" + r.id)}" target="_blank" rel="noopener" style="color:var(--accent)">Mở CapCut ↗</a></div>
      <div class="itemactions">
        <button data-check="${esc(r.id)}">Kiểm tra</button>
        <button data-edit="${esc(r.id)}">Sửa</button>
        <button class="danger" data-del="${esc(r.id)}">Xóa</button>
      </div>
    </article>`,
                )
                .join("")
            : '<div class="empty">Không có mẫu phù hợp.</div>';
          $("cards")
            .querySelectorAll("[data-edit]")
            .forEach((b) => (b.onclick = () => editRecord(b.dataset.edit)));
          $("cards")
            .querySelectorAll("[data-del]")
            .forEach(
              (b) =>
                (b.onclick = () => {
                  if (!confirm("Xóa mẫu " + b.dataset.del + "?")) return;
                  records = records.filter((x) => x.id !== b.dataset.del);
                  statusMap.delete(b.dataset.del);
                  saveLocal();
                  render();
                }),
            );
          $("cards")
            .querySelectorAll("[data-check]")
            .forEach(
              (b) =>
                (b.onclick = async () => {
                  b.disabled = true;
                  b.textContent = "...";
                  await checkStatus(b.dataset.check);
                  render();
                }),
            );
          $("totalCount").textContent = records.length;
          $("trackCount").textContent = records.filter((r) =>
            TRACK_CATEGORIES.includes(r.category),
          ).length;
          $("songCount").textContent = records.reduce(
            (n, r) => n + (r.songs || []).length,
            0,
          );
          $("liveCount").textContent = [...statusMap.values()].filter(
            (s) => s.status === "live",
          ).length;
          document
            .querySelectorAll(".tab-count")
            .forEach((el) => (el.textContent = records.length));
        }

        $("checkAllButton").onclick = async () => {
          if (batchBusy) return;
          const list = getList();
          if (!list.length)
            return msg("batchCheckMessage", "Không có mẫu nào.", "warn");
          batchBusy = true;
          $("checkAllButton").disabled = true;
          let live = 0,
            dead = 0,
            unk = 0;
          for (let i = 0; i < list.length; i++) {
            msg(
              "batchCheckMessage",
              `Đang kiểm tra ${i + 1}/${list.length}: ${list[i].id}...`,
            );
            const r = await checkStatus(list[i].id);
            if (r.status === "live") live++;
            else if (r.status === "dead") dead++;
            else unk++;
            render();
            await new Promise((r) => setTimeout(r, 350));
          }
          batchBusy = false;
          $("checkAllButton").disabled = false;
          msg(
            "batchCheckMessage",
            `Xong ${list.length} mẫu · Sống: ${live} · Chết: ${dead} · Xem lại: ${unk}.`,
            "good",
          );
        };
        ["searchInput", "filterCategory", "sortMode", "sortSongMode"].forEach(
          (id) => $(id).addEventListener("input", render),
        );

        async function checkDrive(auto = false) {
          setConn("", "Đang kiểm tra...");
          try {
            const r = await callDrive("ping");
            if (!r.ok) throw new Error(r.error || "Lỗi phản hồi");
            setConn("ok", "Đã kết nối Drive");
            msg("driveMessage", "Đã kết nối Google Drive.", "good");
            if (auto) {
              const remote = await callDrive("load");
              if (!remote.ok)
                throw new Error(remote.error || "Không tải được dữ liệu");
              const merged = new Map(
                (remote.records || [])
                  .filter((x) => x?.id != null)
                  .map((x) => [String(x.id), clean(x)]),
              );
              records.forEach((x) => merged.set(String(x.id), x));
              records = [...merged.values()];
              saveLocal();
              render();
              msg(
                "driveMessage",
                `Đã nạp dữ liệu (Drive: ${(remote.records || []).length} · Hiện có: ${records.length}).`,
                "good",
              );
            }
          } catch (e) {
            setConn("err", "Lỗi kết nối");
            msg("driveMessage", "Lỗi: " + e.message, "bad");
          }
        }

        $("connectButton").onclick = () => checkDrive(false);
        $("syncButton").onclick = async () => {
          try {
            msg("driveMessage", "Đang đồng bộ lên Drive...");
            const r = await callDrive("save", {
              version: 3,
              records: records.map(clean),
              updatedAt: new Date().toISOString(),
            });
            if (!r.ok) throw new Error(r.error || "Lưu thất bại");
            msg(
              "driveMessage",
              `Đã đồng bộ ${records.length} mẫu lên Drive.`,
              "good",
            );
          } catch (e) {
            msg("driveMessage", "Đồng bộ thất bại: " + e.message, "bad");
          }
        };
        const loadDrive = async () => {
          try {
            const r = await callDrive("load");
            if (!r.ok || !Array.isArray(r.records))
              throw new Error(r.error || "Dữ liệu không hợp lệ");
            if (
              !confirm(
                `Tải ${r.records.length} mẫu từ Drive và thay thế danh sách hiện tại?`,
              )
            )
              return;
            records = r.records.map(clean);
            saveLocal();
            render();
            msg(
              "driveMessage",
              `Đã tải ${records.length} mẫu từ Drive.`,
              "good",
            );
          } catch (e) {
            msg("driveMessage", "Lỗi đọc Drive: " + e.message, "bad");
          }
        };
        $("loadDriveButton").onclick = loadDrive;
        $("refreshButton").onclick = loadDrive;

        $("exportButton").onclick = () => {
          const a = document.createElement("a");
          a.href = URL.createObjectURL(
            new Blob(
              [
                JSON.stringify(
                  {
                    version: 3,
                    updatedAt: new Date().toISOString(),
                    records: records.map(clean),
                  },
                  null,
                  2,
                ),
              ],
              { type: "application/json" },
            ),
          );
          a.download = DRIVE_FILE;
          a.click();
          URL.revokeObjectURL(a.href);
          msg("backupMessage", "Đã xuất JSON.", "good");
        };
        $("importButton").onclick = () => $("importFile").click();
        $("importFile").onchange = async (e) => {
          const f = e.target.files[0];
          if (!f) return;
          try {
            const d = JSON.parse(await f.text()),
              arr = Array.isArray(d) ? d : d.records;
            if (!Array.isArray(arr)) throw new Error("Thiếu mảng records");
            const map = new Map(records.map((r) => [String(r.id), r]));
            arr.forEach((r) => {
              if (r?.id != null) map.set(String(r.id), clean(r));
            });
            records = [...map.values()];
            saveLocal();
            render();
            msg("backupMessage", "Đã nhập và gộp JSON.", "good");
          } catch (err) {
            msg("backupMessage", "Lỗi nhập JSON: " + err.message, "bad");
          }
          e.target.value = "";
        };

        loadLocal();
        $("collectedAt").value = today();
        render();
        checkDrive(true);
      })();
    </script>
  </body>
</html>
