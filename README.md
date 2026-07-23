<html lang="vi">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <meta name="description" content="Chất Lượng, Uy Tín, Tin Cậy." />
    <meta name="author" content="OTISShop" />
    <meta
      name="image"
      content="https://i.pinimg.com/474x/ea/24/e1/ea24e1a0ed40857020ab39336b9fc78c.jpg"
    />
    <title>OTISShop | Chất Lượng, Uy Tín, Tin Cậy.</title>
    <link
      rel="icon"
      type="image/jpeg"
      href="https://i.pinimg.com/474x/ea/24/e1/ea24e1a0ed40857020ab39336b9fc78c.jpg"
    />
    <link
      rel="stylesheet"
      href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css"
    />
    <!-- Google tag (gtag.js) -->
    <script
      async
      src="https://www.googletagmanager.com/gtag/js?id=G-RTE1XGS0BK"
    ></script>
    <script>
      window.dataLayer = window.dataLayer || [];
      function gtag() {
        dataLayer.push(arguments);
      }
      gtag("js", new Date());

      gtag("config", "G-RTE1XGS0BK");
    </script>
    <style>
      html {
        overflow: -moz-scrollbars-none; /* Firefox cũ */
        scrollbar-width: none; /* Firefox mới */
        scroll-behavior: smooth; /* Cuộn mượt */
      }
      ::-webkit-scrollbar {
        width: 0 !important; /* 🎯 Không chiếm không gian */
        height: 0 !important;
        display: none !important; /* 🎯 Ẩn hoàn toàn */
      }
      /* 🎯 Đảm bảo không có padding/margin cho thanh cuộn */
      * {
        box-sizing: border-box;
        margin: 0;
        padding: 0;
      }

      :root {
        --text-size-1: 24px;
      }

      a {
        color: #fff;
        text-decoration: none; /* bỏ gạch chân */
      }

      a:hover {
        color: blue;
      }

      body {
        font-family: sans-serif;
        background: #1e1e1e;
      }

      /* Container cha */
      .SHOPEE,
      .TIKTOK,
      .OTISShop {
        display: flex;
        width: calc(100vw - 20px); /* Chiều rộng bằng 100% cha trừ 20px */
        max-width: 1920px; /* Giới hạn tối đa cũng là 1920px */
        margin: 0 auto; /* Căn giữa container theo chiều ngang */
        flex-direction: column; /* Sắp xếp các phần tử con theo chiều dọc */
        align-items: center; /* Căn giữa theo trục ngang */
        justify-content: flex-start; /* Căn từ trên xuống */
        box-sizing: border-box; /* Padding được tính trong kích thước tổng */
      }

      /* Grid sản phẩm */
      .product-row {
        width: 100%;
        max-width: 1920px;
        margin: 0 auto;
        box-sizing: border-box;
        text-align: center;

        display: grid; /* Sử dụng CSS Grid */
        grid-template-columns: repeat(
          auto-fill,
          minmax(320px, 1fr)
        ); /* Tạo cột tự động */
        justify-content: center; /* Căn giữa grid khi không đủ cột */
        place-items: center; /* 🎯 Căn giữa các item trong từng ô grid */
        gap: 5px; /* Khoảng cách giữa các ô grid */
      }

      .product-row2 {
        width: auto;
        display: flex;
        flex-direction: row;
        align-items: center;

        border-radius: 2px;
        text-align: center;
        box-sizing: border-box;
        flex: 0 0 auto; /* Đảm bảo phần tử không bị co giãn */
      }

      .product-column {
        width: 320px;
        display: flex;
        flex-direction: column;
        align-items: center;
        background-image: url("https://i.pinimg.com/736x/3a/cb/1b/3acb1b0bf256c9cb84cd785018970842.jpg");
        background-repeat: repeat-y; /* Không lặp hình nền */
        background-size: 100% auto; /* Giữ nguyên chiều cao hình ảnh */
        border-radius: 5px;
        text-align: center;
        box-sizing: border-box;
        flex: 0 0 auto; /* Đảm bảo phần tử không bị co giãn */
      }

      /* Phần sản phẩm */
      .product-column2 {
        width: 210px;
        height: 110px;
        display: flex;
        background-color: #f5f5f5a5;
        flex-direction: column;
        align-items: auto;
        border-radius: 0 5px 5px 0;
        justify-content: center; /* Căn giữa các phần tử theo chiều ngang */
        align-items: center; /* Căn giữa các phần tử theo chiều dọc (nếu cần) */
        box-sizing: border-box;
        flex: 0 0 auto; /* Đảm bảo phần tử không bị co giãn */
      }
      /* Ảnh sản phẩm */
      .product-row2 img {
        width: 110px;
        height: 110px;
        object-fit: cover;
        border-radius: 5px 0 0 5px;
      }

      .product-description {
        top: calc(50%);
        left: 50%;
        transform: translate(
          -50%,
          -50%
        ); /* Dịch chuyển để căn giữa chính xác */
        position: fixed;
        display: none;
        width: 100%;
        height: 100%;
        color: #000;
        background-color: #616161cd;
        flex-direction: column;
        justify-items: center;
        align-items: center;
        z-index: 999;
      }

      .description-img {
        display: flex;
        flex-direction: row;
        align-items: center;
        justify-content: center;
        width: 100%;
        height: 17%;
        gap: 5px;
      }

      .description-text {
        position: fixed;
        display: flex;
        flex-direction: column;
        text-align: left;
        width: 100%;
        height: 83%;
        background-color: #ffffffe3;
      }

      .description-text p {
        margin: 1.5% 0.5% 1% 2%;
        width: 97.5%;
        font-size: 12px;
        font-weight: 600;
      }
      .description-text a {
        margin: 0.2% 0.5% 0.2% 4.5%;
        width: 95%;
        display: flex;
        flex-wrap: wrap;
        font-size: 11px;
        font-weight: 400;
      }
      .description-text i {
        width: 100%;
        display: flex;
        flex-direction: row;
        align-items: center;
        justify-content: center;
      }
      .product-column .name {
        color: #000000;
        margin: 2.5px;
        font-size: 13px;
        font-weight: 600;
      }
      /* Nút điều hướng */
      .product-actions {
        width: auto;
        height: auto;
        display: flex; /* Thiết lập container làm flexbox */
        justify-content: center; /* Căn giữa các phần tử theo chiều ngang */
        align-items: center; /* Căn giữa các phần tử theo chiều dọc (nếu cần) */
      }
      .product-actions img {
        width: 26px;
        height: 26px;
        border-radius: 50%;
        margin: 2px 4px;
      }
      .oder,
      .save,
      .link {
        margin: 2px;
        width: auto;
        min-width: 60px;
        height: 24px;
        font-size: 11px; /* Kích thước chữ */
        font-weight: 550; /* Độ đậm của chữ */
        text-align: center; /* Căn giữa chữ theo chiều ngang */
        justify-content: center; /* Căn giữa ngang */
        align-items: center; /* Căn giữa dọc */
        color: rgb(0, 0, 0); /* Màu chữ */
        border-radius: 5px;
      }
      .div-style {
        display: flex;
        flex-direction: row;
        align-items: center;
        justify-content: center;
        margin-top: 5px;
        gap: 50px;
      }
      .div-style2 {
        width: 70px;
        height: 26px;
        border-radius: 3px;
        font-weight: 550;
      }
      .styler {
        width: 100%;
        display: flex;
        flex-direction: row;
        align-items: center;
        justify-content: center;
        font-size: 11px;
        margin-top: 3px;
        height: 15px;
        color: white;
        background-color: #8787878f;
      }
      .oder {
        background-color: #58e139;
      }
      .oder:hover {
        background-color: #04a504;
      }
      .save {
        background-color: #589eff;
      }
      .save:hover {
        background-color: #2c6bff;
      }
      .link {
        background-color: #e772f4;
      }
      .link:hover {
        background-color: #d62cd6;
      }
      /* Phần floating icons */
      .icon-container {
        position: fixed;
        bottom: 10px;
        right: 10px;
        display: flex;

        flex-direction: column; /* Xếp các phần tử theo chiều ngang */
        align-items: center; /* Căn giữa các phần tử theo chiều ngang */
        justify-content: center;
        gap: 10px; /* Phân bố đều khoảng cách giữa các phần tử */
        height: auto; /* Chiều cao của container (thay đổi tuỳ theo số lượng và kích thước các phần tử) */
      }
      /* Các phần tử icon */
      .icon {
        border-radius: 50%;
        display: flex;
        width: 45px;
        height: 45px;
        align-items: center;
        justify-content: center;
        transition:
          transform 0.5s ease,
          box-shadow 0.5s ease;
        box-shadow: 0 0 8px #000000;
      }
      .icon:active {
        transform: scale(1.2); /* Phóng to */
        border-radius: 50%;
      }
      .icon img {
        width: 100%;
        height: 100%;
        object-fit: cover;
        border-radius: 50%;
      }
      /* Hộp thông tin */
      .contact-Content {
        position: fixed;
        background-color: #ffffff;
        border-radius: 10px;
        padding: 10px;
        width: 95%;
        max-width: 400px;
        top: 50%;
        left: 50%;
        transform: translate(
          -50%,
          -50%
        ); /* Dịch chuyển để căn giữa chính xác */
        box-shadow: 0 6px 16px rgba(0, 0, 0, 0.1);
        transition: transform 2s ease;
        border: 2px solid black;
        z-index: 999;
      }
      .contact-Home {
        position: fixed;
        background-color: #ffffff;
        display: flex;
        flex-direction: column;
        justify-content: center;
        align-items: center;
        border-radius: 10px;
        padding: 10px;
        width: 95%;
        max-width: 400px;
        top: 50%;
        left: 50%;
        transform: translate(
          -50%,
          -50%
        ); /* Dịch chuyển để căn giữa chính xác */
        box-shadow: 0 6px 16px rgba(0, 0, 0, 0.1);
        transition: transform 2s ease;
        border: 2px solid black;
        z-index: 999;
      }
      .contact-Style {
        position: fixed;
        background-color: #ffffff;
        display: flex;
        flex-direction: column;
        justify-content: center;
        align-items: center;
        border-radius: 10px;
        padding-bottom: 10px;
        gap: 10px;
        width: 95%;
        max-width: 380px;
        top: 50%;
        left: 50%;
        transform: translate(
          -50%,
          -50%
        ); /* Dịch chuyển để căn giữa chính xác */
        border: 0.5px solid black;
        z-index: 999;
      }

      /* Ẩn ban đầu */
      .contact-Home,
      .contact-Style {
        display: none;
      }
      /* Hiện ban đầu */
      .contact-Content {
        display: block;
      }
      .contact-Content h3,
      .contact-Home h3 {
        margin: 0;
        font-size: 16px;
        color: #000000;
        display: flex;
        justify-content: center;
        align-items: center;
        font-weight: 600;
      }
      .contact-Content p,
      .contact-Home p {
        margin: 2.5px 0;
        font-size: 13px;
        color: #000000;
        text-align: left;
      }
      .contact-Content li,
      .contact-Home li {
        margin: 2.5px 0;
        font-size: 13px;
        color: #000000;
        text-align: left;
      }
      .contact-Style h3 {
        font-size: 14px;
        color: #000000;
        text-align: center;
      }
      .header2 {
        width: 100%;
        max-width: 390px;
        padding: 5px;
        display: flex;
        flex-direction: row;
        align-items: center;
        justify-content: center;
        height: auto;
        gap: 15px;
        background-color: rgb(255, 255, 255);
      }
      /* HÀM TẠO 4 MÙA */
      #effect-container {
        position: fixed;
        top: 0;
        left: 0;
        z-index: 1001;
        width: 100%;
        height: 100%;
        pointer-events: none;
      }

      .effect {
        position: absolute;
        top: -50px;
        background-size: contain;
        background-repeat: no-repeat;
        opacity: 1;
        pointer-events: none;
        animation: fall linear infinite;
      }

      @keyframes fall {
        0% {
          transform: translateY(-10px) rotate(0deg);
          opacity: 1;
        }
        100% {
          transform: translateY(105vh) rotate(360deg);
          opacity: 0;
        }
      }

      html {
        overflow: -moz-scrollbars-none; /* Firefox cũ */
        scrollbar-width: none; /* Firefox mới */
        scroll-behavior: smooth; /* Cuộn mượt */
      }
      ::-webkit-scrollbar {
        width: 0 !important; /* 🎯 Không chiếm không gian */
        height: 0 !important;
        display: none !important; /* 🎯 Ẩn hoàn toàn */
      }
      /* 🎯 Đảm bảo không có padding/margin cho thanh cuộn */
      * {
        box-sizing: border-box;
        margin: 0;
        padding: 0;
      }

      :root {
        --text-size-1: 24px;
      }

      a {
        color: #fff;
        text-decoration: none; /* bỏ gạch chân */
      }

      a:hover {
        color: blue;
      }

      body {
        font-family: "Segoe UI", sans-serif;
        background-color: #000000;
        color: #ffffff;
      }

      /* Header */
      .body-top {
        width: 100vw;
        height: 75px;
        background-color: #000000;
        position: fixed;
        top: 0;
        left: 0;
        display: flex; /* dùng flexbox để căn giữa nội dung */
        align-items: center;
        align-content: center;
        justify-content: center;
      }

      .body-top .img {
        width: min(100px, 10%);
        height: 100%;
        display: flex;
        align-items: center;
        justify-content: center;
      }

      .body-top .img img {
        height: 60px;
        border-radius: 50%;
        margin: auto;
        box-shadow:
          0 0 10px rgb(226, 226, 226),
          0 0 10px rgb(250, 250, 250);
      }

      .menu {
        display: flex;
        justify-content: center;
        align-items: center;
        height: 100%;
        width: max(80%, 100% - 200px);
      }

      .menu label {
        width: max(120px, 30%);
        text-align: center;
        padding: 0px 5px;
      }

      .menu label a {
        width: 100%;
        font-size: clamp(15px, 1.8vw, 24px);
        font-family: "Montserrat", sans-serif;
        letter-spacing: 1px;
        text-align: center;
        padding: 0px 5px;
        color: #ffffff;
        font-weight: 600;
        text-decoration: none;
      }

      .menu label a:hover {
        color: rgba(123, 226, 255, 0.867);
      }

      @media (max-width: 600px) {
        .body-top {
          height: 25px;
        }

        .body-top .img {
          display: none;
        }

        .menu {
          width: 100%;
        }

        .menu label {
          width: 30%;
        }

        .menu label a {
          font-size: 15px;
        }
      }

      .body-bottom {
        position: absolute;
        top: 80px;
        left: 50%;
        transform: translateX(-50%); /* dịch tâm khối về chính giữa */

        width: 100vw;
        min-width: 360px;
        height: calc(100vh - 80px);
        overflow-x: scroll;

        font-family: "Segoe UI", sans-serif;
        background-color: #000000;
        color: #ffffff;
      }

      @media (max-width: 600px) {
        .body-bottom {
          top: 30px;
          height: calc(100vh - 30px);
        }
      }

      .header {
        width: 100vw;
        padding: 10px 20px 15px 20px;
        min-width: 360px;
        height: auto;
        display: flex;
        background-color: #000000;
        border-top: 2px solid #ffffff;
        align-items: center;
        align-content: center;
        justify-items: center;
        justify-content: center;
      }

      .header strong {
        font-size: clamp(14px, 1.8vw, 24px);
        color: #ffffff;
        height: 28px;
        text-shadow:
          0 0 2px rgba(255, 255, 255, 0.748),
          0 0 5px rgb(122, 177, 255);
      }

      /* VIDEO REVIEW */
      .video-container {
        width: 100%;
        height: auto;
        min-width: 320px;
        max-height: calc(100dvh - 80px);
        aspect-ratio: 16 / 9;
        margin: 0 auto;
        border-radius: 5px;
        display: flex;
        background: #000000;
        align-items: center; /* Căn giữa theo chiều dọc */
        align-content: center;
        justify-content: center; /* Căn giữa theo chiều ngang */
        justify-items: center;
        position: relative;
        flex-direction: column; /* Nếu bạn có nhiều post, vẫn xếp theo dòng */
      }

      @media (max-width: 600px) {
        .video-container {
          max-height: calc(100dvh - 30px);
        }
      }

      .filter-container {
        display: flex;
        flex-wrap: wrap;
        justify-content: center;
        align-items: center;
        background-color: #36daff;
        gap: 5px;
        padding: 5px;
        width: 100%;
        height: auto;
      }

      .filter-select {
        font-size: 13px;
        border-radius: 3px;
        height: 18px;
        border: 1px solid black;
      }

      .filter-count,
      .filter-date {
        display: flex;
        align-items: center;
        justify-content: center;
        background-color: #f0f0f0;
        border: 1px solid black;
        border-radius: 3px;
        height: 18px;
        line-height: 13px;
      }

      .filter-date a,
      .filter-count a {
        text-decoration: none;
        font-size: 13px;
        color: #000;
      }

      .show-product {
        width: 100%;
        height: auto;
        padding: 10px;
        gap: 10px;
        min-width: 320px;
        margin: 0 auto;
        display: flex;
        flex-wrap: wrap;
        background: none;
        align-items: center; /* Căn giữa theo chiều dọc */
        align-content: center;
        justify-content: center; /* Căn giữa theo chiều ngang */
        justify-items: center;
      }

      .show-product .items {
        width: clamp(150px, calc(12vw - 20px), calc(50vw - 20px));
        height: auto;
        margin: 0 auto;
        display: flex;
        flex-direction: column;
        aspect-ratio: 3/4;
        box-shadow: 0 0 5px #ffffff;
        border-radius: 5px;
        align-items: center; /* Căn giữa theo chiều dọc */
        align-content: center;
        justify-content: center; /* Căn giữa theo chiều ngang */
        justify-items: center;
      }

      .show-product .items img {
        width: 100%;
        aspect-ratio: 1;
        border-top-left-radius: 5px;
        border-top-right-radius: 5px;
      }

      .show-product .items .caption,
      .show-product .items .button {
        width: 100%;
        flex: 1;
        padding: 1.5px 0;
        display: flex;
        background-color: #000000;
        text-align: center;
        justify-content: center; /* Căn giữa theo chiều ngang */
        justify-items: center;
        align-items: center; /* Căn giữa theo chiều dọc */
      }

      .show-product .items .caption strong {
        width: 100%;
        font-weight: 400;
        font-size: clamp(12px, 1.2vw, 16px);
        line-height: 1;
        padding: 1.5px 5px;
        color: #ffffff;
        text-align: start;

        display: -webkit-box;
        -webkit-box-orient: vertical;
        -webkit-line-clamp: 2; /* Giới hạn 2 dòng */
        line-clamp: 2; /* Giới hạn 2 dòng */
        overflow: hidden;
      }

      .show-product .items .button button {
        width: 60%;
        display: flex;
        font-size: clamp(12px, 1.2vw, 16px);
        line-height: 1;
        padding: 1.5px;
        border: none;
        color: #000000;
        border-radius: 2.5px;
        box-shadow: inset 0 0 2px #000000;
        background-color: #ff6b6b;
        margin: 0 auto;
        text-align: center;
        justify-content: center; /* Căn giữa theo chiều ngang */
        justify-items: center;
        align-items: center; /* Căn giữa theo chiều dọc */
      }

      .show-product .items .button button:hover {
        box-shadow: 0 0 2px #ffffff;
      }

      .video-content {
        display: flex;
        flex-wrap: wrap;
        justify-content: center;
        align-items: stretch;
        width: 100vw;
        background: black;
        gap: 10px;
        padding: 10px;
      }

      .video-content .video-box {
        flex: 1 1 420px;
        max-width: 50%;
        aspect-ratio: 16/9;
        background-color: #000000;
      }

      .video-content .video-box iframe {
        width: 100%;
        height: 100%;
        border: none;
      }

      @media (max-width: 900px) {
        .video-content .video-box {
          flex: 1 1 360px;
        }
      }

      @media (max-width: 600px) {
        .video-content .video-box {
          flex: 1 1 300px;
          max-width: 100%;
        }
      }

      .body-bottom .view {
        display: none;
      }

      .body-bottom .view.active {
        display: flex;
      }

      .related-brand {
        display: flex;
        flex-wrap: wrap;
        justify-content: space-around;
        align-items: stretch;
        width: 100vw;
        padding: 10px;
        background: black;
        gap: 10px;
      }

      .related-brand .brand-card {
        width: 25%;
        max-width: 300px;
        min-width: 240px;
        box-shadow: 0 0 5px #ffffff;
        background-color: none;
        display: flex;
        border-radius: 10px;
      }

      .related-brand .brand-card .brand-image {
        display: flex;
        width: 70px;
        height: 70px;
        border-top-left-radius: 10px;
        border-bottom-left-radius: 10px;
      }

      .related-brand .brand-card .brand-content {
        display: flex;
        width: calc(100% - 70px);
        min-width: 170px;
        padding: 5px 0;
        background-color: #2c2c2c;
        flex-direction: column;
        justify-content: space-between;
        align-items: flex-start;
        border-top-right-radius: 10px;
        border-bottom-right-radius: 10px;
        gap: 5px;
      }

      .related-brand .brand-card .brand-content span {
        padding: 0 10px;
        font-size: 14px;
        color: #ffffff;
      }

      .body-bottom .related-brand .brand-card .brand-content span a {
        text-decoration: none;
        font-weight: 600;
      }

      .related-brand .brand-card .brand-content .brand-social {
        display: flex;
        width: 100%;
        margin: 0 auto;
        justify-content: space-around;
      }

      .related-brand .brand-card .brand-content .brand-social i:hover,
      .related-brand .brand-card .brand-content .brand-social i:active {
        color: var(--social-color);
      }

      /* FOOTER */
      .footer {
        width: 100%;
        height: auto;
        min-width: 300px;
        margin: 0 auto;
        display: flex;
        flex-wrap: wrap;
        background: #2a2a2a;
        align-items: center; /* Căn giữa theo chiều dọc */
        align-content: center;
        justify-content: center; /* Căn giữa theo chiều ngang */
        justify-items: center;
        position: relative;
      }

      .footer .f-left,
      .footer .f-center,
      .footer .f-right {
        min-width: 360px;
        flex: 1;
        height: min-content;
        min-width: 300px;
        margin: 0 auto;
        display: flex;
        align-items: center; /* Căn giữa theo chiều dọc */
        align-content: center;
        justify-content: center; /* Căn giữa theo chiều ngang */
        justify-items: center;
        position: relative;
        flex-direction: column; /* Nếu bạn có nhiều post, vẫn xếp theo dòng */
      }

      .footer span {
        width: 100%;
        height: 30px;
        min-width: 300px;
        margin: 0;
        display: flex;
        padding: 0 15px;
        font-size: 18px;
        font-weight: 600;
        color: white;
        background-color: rgba(67, 67, 67, 0.708);
        justify-content: center; /* Căn giữa theo chiều ngang */
        justify-items: center;
        align-items: left;
        position: relative;
        flex-direction: column; /* Nếu bạn có nhiều post, vẫn xếp theo dòng */
      }

      .footer .f-content {
        width: 100%;
        height: fit-content;
        min-height: 30px;
        min-width: 300px;
        margin: 0;
        display: flex;
        padding: 5px 10px;
        align-items: center; /* Căn giữa theo chiều dọc */
        align-content: center;
        justify-content: center; /* Căn giữa theo chiều ngang */
        justify-items: center;
        position: relative;
        flex-direction: column; /* Nếu bạn có nhiều post, vẫn xếp theo dòng */
      }

      .footer .f-content a {
        color: rgb(195, 195, 195);
        width: 100%;
        display: flex;
        height: 20px;
        font-size: 15px;
        text-decoration: none;
      }

      .footer .f-content a i {
        margin-right: 3px;
        width: 20px;
        display: flex;
        align-items: center;
        justify-content: center;
        justify-items: center;
      }

      .footer .f-content a:hover,
      .footer .f-content a:active {
        color: #ededed;
      }

      @media (max-width: 990px) {
        .footer .f-left,
        .footer .f-center {
          width: calc(100% / 2);
        }

        .footer .f-right {
          width: 100%;
        }
      }

      @media (max-width: 660px) {
        .footer .f-left,
        .footer .f-center,
        .footer .f-right {
          width: 100%;
        }
      }

      /* COPYRIGHT */
      .copyright {
        font-size: 15px;
        text-align: center;
        opacity: 0.8;
        line-height: 1.5;
        color: #c1c1c1; /* xám dịu */
        color: #82d5ff;
      }
    </style>
  </head>
  <body>
    <!-- Header Logo -->
    <div class="body-top">
      <div class="img">
        <img
          src="https://raw.githubusercontent.com/OTVGroup/OTVGroup/main/Picture/Avatar%20-%20OTISShop.jpg"
          alt="Background"
        />
      </div>
      <div class="menu">
        <label data-target="introduce"><a>GIỚI THIỆU</a></label>
        <label data-target="product"><a>SẢN PHẨM</a></label>
        <label data-target="contact"><a>LIÊN HỆ</a></label>
      </div>
      <div class="img">
        <img
          src="https://raw.githubusercontent.com/OTVGroup/OTVGroup/main/Picture/Avatar%20-%20OTISShop.jpg"
          alt="Background"
        />
      </div>
    </div>

    <div class="body-bottom">
      <!-- VIDEO -->
      <div class="video-container introduce view active"></div>
      <script>
        const fixedVideo = "PLE0lpDukFc";
        let player;

        // load youtube api
        function loadYouTubeAPI() {
          return new Promise((resolve) => {
            if (window.YT && YT.Player) return resolve();

            const tag = document.createElement("script");
            tag.src = "https://www.youtube.com/iframe_api";
            document.body.appendChild(tag);

            window.onYouTubeIframeAPIReady = () => resolve();
          });
        }

        function createPlayer() {
          const container = document.querySelector(".video-container");

          player = new YT.Player(container, {
            videoId: fixedVideo,
            playerVars: {
              autoplay: 1,
              mute: 1,
              controls: 0, // hiện control
              rel: 1,
              modestbranding: 0,
              loop: 1,
              playlist: fixedVideo, // bắt buộc để loop
              fs: 0, // bỏ fullscreen
              iv_load_policy: 3, // bỏ annotation
            },
            events: {
              onReady: (e) => e.target.playVideo(),
            },
          });
        }

        async function init() {
          await loadYouTubeAPI();
          createPlayer();
        }

        init();
      </script>

      <div class="header introduce view active">
        <strong>NEW VIDEOS</strong>
      </div>
      <div class="video-content introduce view active" id="playlist"></div>
      <script>
        document.addEventListener("DOMContentLoaded", async () => {
          const channelId = "UCPSdlXC_DSsACBNwbcwaGCw";
          const container = document.getElementById("playlist");

          if (!container) {
            console.error("Không tìm thấy #playlist");
            return;
          }

          const url =
            "https://api.rss2json.com/v1/api.json?rss_url=" +
            encodeURIComponent(
              `https://www.youtube.com/feeds/videos.xml?channel_id=${channelId}`,
            );

          try {
            const response = await fetch(url);

            if (!response.ok) {
              throw new Error(`HTTP ${response.status}`);
            }

            const data = await response.json();

            console.log(data);

            if (!data.items || data.items.length === 0) {
              container.innerHTML = "<p>Không có video.</p>";
              return;
            }

            // Xóa nội dung cũ
            container.innerHTML = "";

            // Lấy đúng 3 video mới nhất
            data.items.slice(0, 6).forEach((video) => {
              let videoId = "";

              if (video.link.includes("/shorts/")) {
                videoId = video.link.split("/shorts/")[1].split("?")[0];
              } else {
                videoId = new URL(video.link).searchParams.get("v");
              }

              if (!videoId) return;

              container.insertAdjacentHTML(
                "beforeend",
                `
                <div class="video-box">
                    <iframe
                        width="100%"
                        height="315"
                        src="https://www.youtube.com/embed/${videoId}"
                        title="${video.title}"
                        loading="lazy"
                        allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
                        allowfullscreen>
                    </iframe>
                </div>
                `,
              );
            });
          } catch (err) {
            console.error(err);
            container.innerHTML = "<p>Lỗi khi tải video.</p>";
          }
        });
      </script>

      <!-- Thanh Bộ Lọc -->
      <div class="filter-container product view active">
        <select id="category-select" class="filter-select" style="width: 168px">
          <option value="all" selected style="background-color: #d8d8d8">
            Phân Loại Ngành Hàng
          </option>
          <option value="TT">Thời Trang</option>
          <option value="SK">Sức Khỏe & Làm Đẹp</option>
          <option value="DT">Thiết Bị Điện Tử</option>
          <option value="DS">Nhà Cửa & Đời Sống</option>
          <option value="MB">Mẹ & Bé</option>
          <option value="DL">Thể Thao & Du Lịch</option>
          <option value="TD">Tiêu Dùng & Thực Phẩm</option>
          <option value="VP">Văn Phòng & Đồ Chơi</option>
          <option value="PK">Trang Sức & Phụ Kiện</option>
          <option value="OD">Khác</option>
        </select>

        <div
          style="
            gap: 5px;
            display: flex;
            flex-direction: row;
            align-items: center;
          "
        >
          <select id="shop-select" class="filter-select" style="width: 128px">
            <option value="all" selected style="background-color: #d8d8d8">
              Nền Tảng
            </option>
            <option value="SHOPEE">Shopee</option>
            <option value="TIKTOK">TikTok</option>
            <option value="OTISShop">OTISShop</option>
          </select>

          <div class="filter-count" style="width: 38px">
            <a id="product-count">0</a>
          </div>
        </div>

        <div class="filter-date" style="width: 168px">
          <a> Cập Nhật: <b>13.03.2025</b></a>
        </div>
      </div>
      <div id="show-product" class="show-product product view active"></div>
      <script>
        const products = {
          SHOPEE: [
            {
              id: "TT220726",
              category: "TT",
              name: "TT220726 | Set áo sơ mi thêu nơ nhỏ kèm chân váy 2 tầng.",
              imgSrc1:
                "https://raw.githubusercontent.com/OTVGroup/OTVGroup/main/Picture/Avatar%20-%20OTISShop.jpg",
              link: "https://shopee.vn/...",
            },
            {
              id: "TT210726",
              category: "TT",
              name: "TT210726 | Áo khoác trần trám phao nhẹ kèm nơ đính rời kiểu tiểu thư.",
              imgSrc1:
                "https://raw.githubusercontent.com/OTVGroup/OTVGroup/main/Picture/Avatar%20-%20OTISShop.jpg",
              link: "https://shopee.vn/...",
            },
            {
              id: "TT200726",
              category: "TT",
              name: "TT200726 | Set bộ cardigan cộc tay nam nữ cổ V phối quần ống rộng.",
              imgSrc1:
                "https://raw.githubusercontent.com/OTVGroup/OTVGroup/main/Picture/Avatar%20-%20OTISShop.jpg",
              link: "https://shopee.vn/...",
            },
            {
              id: "TT190726",
              category: "TT",
              name: "TT190726 | Đầm trễ vai phối nơ, chân váy xòe tầng voan 2 lớp.",
              imgSrc1:
                "https://raw.githubusercontent.com/OTVGroup/OTVGroup/main/Picture/Avatar%20-%20OTISShop.jpg",
              link: "https://shopee.vn/...",
            },
            {
              id: "TT180726",
              category: "TT",
              name: "TT180726 | Áo phông nam in chữ form Oversize phối sọc vai.",
              imgSrc1:
                "https://raw.githubusercontent.com/OTVGroup/OTVGroup/main/Picture/Avatar%20-%20OTISShop.jpg",
              link: "https://shopee.vn/...",
            },
            {
              id: "TT170726",
              category: "TT",
              name: "TT170726 | Váy nhung trễ vai buộc nơ phối tay bồng tiểu thư.",
              imgSrc1:
                "https://raw.githubusercontent.com/OTVGroup/OTVGroup/main/Picture/Avatar%20-%20OTISShop.jpg",
              link: "https://shopee.vn/...",
            },
          ],

          TIKTOK: [
            {
              id: "TT330001",
              category: "TT",
              name: "Áo thun form rộng Unisex",
              imgSrc1:
                "https://raw.githubusercontent.com/OTVGroup/OTVGroup/main/Picture/Avatar%20-%20OTISShop.jpg",
              link: "https://vt.tiktok.com/...",
            },
          ],

          OTISShop: [
            {
              id: "PK440001",
              category: "PK",
              name: "Đồng hồ thời trang nữ",
              imgSrc1:
                "https://raw.githubusercontent.com/OTVGroup/OTVGroup/main/Picture/Avatar%20-%20OTISShop.jpg",
              link: "https://example.com/buy/PK440001",
            },
          ],
        };

        function filterProducts() {
          const shop = document.getElementById("shop-select").value;
          const category = document.getElementById("category-select").value;
          const container = document.getElementById("show-product");
          container.innerHTML = "";
          let count = 0;
          Object.keys(products).forEach((shopName) => {
            if (shop !== "all" && shopName !== shop) return;
            products[shopName].forEach((product) => {
              if (category !== "all" && product.category !== category) return;
              count++;
              container.insertAdjacentHTML(
                "beforeend",
                `
                        <div class="items">
                            <img src="${product.imgSrc1}" alt="${product.name}">
                            <div class="caption">
                                <strong>${product.name}</strong>
                            </div>
                            <div class="button">
                              <button
                                  onclick="window.open('${product.link}','_blank')">
                                  Xem Ngay
                              </button>
                            </div>
                        </div>
                    `,
              );
            });
          });
          document.getElementById("product-count").textContent = count;
        }

        // Gọi hàm lọc sản phẩm khi thay đổi điều kiện
        document
          .getElementById("shop-select")
          .addEventListener("change", filterProducts);
        document
          .getElementById("category-select")
          .addEventListener("change", filterProducts);
        // Thực hiện lần đầu khi trang được tải
        filterProducts();
      </script>

      <!-- Related Brands -->
      <div class="header contact view active">
        <strong>RELATED BRANDS</strong>
      </div>
      <div class="related-brand">
        <div class="brand-card">
          <img
            src="https://raw.githubusercontent.com/OTVGroup/OTVGroup/main/Picture/Avatar%20-%20OTISStudy.png"
            alt="OTISStudy"
            class="brand-image"
          />
          <div class="brand-content">
            <span>
              <a href="https://otvgroup.github.io/OTISStudy" target="_blank">
                OTISStudy
              </a>
              | Khởi Đầu Nhỏ, Thành Công Lớn!
            </span>
            <div class="brand-social">
              <i
                class="fa-brands fa-facebook-f"
                onclick="
                  window.open(
                    'https://www.facebook.com/OTV.OTISStudy',
                    '_blank',
                  )
                "
                style="--social-color: #008cff"
              ></i>
              <i
                class="fa-brands fa-youtube"
                onclick="
                  window.open('https://www.youtube.com/@otisstudyvn', '_blank')
                "
                style="--social-color: #ff3b3b"
              ></i>
              <i
                class="fa-brands fa-tiktok"
                onclick="
                  window.open('https://www.tiktok.com/@otisstudyvn', '_blank')
                "
                style="--social-color: #d22eff"
              ></i>
            </div>
          </div>
        </div>

        <div class="brand-card">
          <img
            src="https://raw.githubusercontent.com/OTVGroup/OTVGroup/main/Picture/Avatar%20-%20OTISStore.png"
            alt="OTISStore"
            class="brand-image"
          />
          <div class="brand-content">
            <span>
              <a href="https://otvgroup.github.io/OTISStore" target="_blank">
                OTISStore
              </a>
              | Uy Tín Tạo Nên Thương Hiệu!
            </span>
            <div class="brand-social">
              <i
                class="fa-brands fa-facebook-f"
                onclick="
                  window.open(
                    'https://www.facebook.com/OTV.OTISStore',
                    '_blank',
                  )
                "
                style="--social-color: #008cff"
              ></i>
              <i
                class="fa-brands fa-youtube"
                onclick="
                  window.open('https://www.youtube.com/@otisstorevn', '_blank')
                "
                style="--social-color: #ff3b3b"
              ></i>
              <i
                class="fa-brands fa-tiktok"
                onclick="
                  window.open('https://www.tiktok.com/@otisstorevn', '_blank')
                "
                style="--social-color: #d22eff"
              ></i>
            </div>
          </div>
        </div>

        <div class="brand-card">
          <img
            src="https://raw.githubusercontent.com/OTVGroup/OTVGroup/main/Picture/Avatar%20-%20OTISShop.jpg"
            alt="OTISShop"
            class="brand-image"
          />
          <div class="brand-content">
            <span>
              <a href="https://otvgroup.github.io/OTISShop" target="_blank">
                OTISShop
              </a>
              | Uy Tín, Chất Lượng, Tin Cậy!
            </span>
            <div class="brand-social">
              <i
                class="fa-brands fa-facebook-f"
                onclick="
                  window.open('https://www.facebook.com/OTV.OTISShop', '_blank')
                "
                style="--social-color: #008cff"
              ></i>
              <i
                class="fa-brands fa-youtube"
                onclick="
                  window.open('https://www.youtube.com/@otisshopvn', '_blank')
                "
                style="--social-color: #ff3b3b"
              ></i>
              <i
                class="fa-brands fa-tiktok"
                onclick="
                  window.open('https://www.tiktok.com/@otisshopvn', '_blank')
                "
                style="--social-color: #d22eff"
              ></i>
            </div>
          </div>
        </div>

        <div class="brand-card">
          <img
            src="https://raw.githubusercontent.com/OTVGroup/OTVGroup/main/Picture/Avatar%20-%20OTISFilms.jpg"
            alt="OTISFilms"
            class="brand-image"
          />
          <div class="brand-content">
            <span>
              <a href="https://otvgroup.github.io/OTISFilms" target="_blank">
                OTISFilms
              </a>
              | Xem Phải Chất, Review Phải Thật!
            </span>
            <div class="brand-social">
              <i
                class="fa-brands fa-facebook-f"
                onclick="
                  window.open(
                    'https://www.facebook.com/OTV.OTISFilms',
                    '_blank',
                  )
                "
                style="--social-color: #008cff"
              ></i>
              <i
                class="fa-brands fa-youtube"
                onclick="
                  window.open('https://www.youtube.com/@otisfilmsvn', '_blank')
                "
                style="--social-color: #ff3b3b"
              ></i>
              <i
                class="fa-brands fa-tiktok"
                onclick="
                  window.open('https://www.tiktok.com/@otisfilmsvn', '_blank')
                "
                style="--social-color: #d22eff"
              ></i>
            </div>
          </div>
        </div>
      </div>

      <!-- FOOTER -->
      <div class="footer">
        <div class="f-left">
          <span class="f-header">OTVGroup</span>
          <div class="f-content">
            <a href="https://maps.app.goo.gl/6Eh4xp7Ainpmf6FZ9" target="_blank">
              <i class="fas fa-map-marker-alt"></i>Ho Chi Minh, Viet Nam
            </a>
            <a href="mailto:otvgroupcontact@gmail.com" target="_blank">
              <i class="fas fa-envelope"></i>otvgroupcontact@gmail.com
            </a>
            <a href="tel:+84329022431" target="_blank">
              <i class="fa fa-phone"></i>+84 329 022 431
            </a>
          </div>
        </div>
        <div class="f-center">
          <span class="f-header">MENU</span>
          <div class="f-content">
            <a href="#home" data-target="s-home">
              <i class="fa fa-home"></i>Trang Chủ
            </a>
            <a href="#info" data-target="s-info">
              <i class="fa-solid fa-address-card"></i>Giới Thiệu
            </a>
            <a href="#service" data-target="s-service">
              <i class="fa-solid fa-briefcase"></i>Dịch Vụ
            </a>
          </div>
        </div>
        <div class="f-right">
          <span class="f-header">LIÊN KẾT</span>
          <div class="f-content">
            <a href="https://www.facebook.com/OTV.OTISShop/">
              <i class="fab fa-facebook-f"></i>Facebook
            </a>
            <a href="https://www.youtube.com/@OTISShopVN">
              <i class="fab fa-youtube"></i>YouTube
            </a>
            <a href="https://www.tiktok.com/@otisshopvn">
              <i class="fab fa-tiktok"></i>Tik Tok
            </a>
          </div>
        </div>
      </div>
      <div class="copyright">
        © <span id="year"></span> OTVGroup. Tất cả các quyền được bảo lưu.
      </div>
    </div>
    <!-- ACTIVE MENU -->
    <script>
      const labels = document.querySelectorAll(".menu label");
      labels.forEach((label) => {
        label.addEventListener("click", () => {
          const target = label.dataset.target;
          // active menu
          labels.forEach((l) => l.classList.remove("active"));
          label.classList.add("active");
          // show nội dung
          document
            .querySelectorAll(".view")
            .forEach((v) => v.classList.remove("active"));
          document
            .querySelectorAll("." + target)
            .forEach((v) => v.classList.add("active"));
        });
      });
    </script>
  </body>
</html>


