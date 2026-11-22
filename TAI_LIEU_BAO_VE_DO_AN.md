# TÀI LIỆU GIẢI THÍCH TOÀN BỘ HỆ THỐNG & HƯỚNG DẪN TRẢ LỜI BẢO VỆ ĐỒ ÁN
**Dự án:** Website Bán & Tự Thiết Kế Đồng Phục **VERDE** (`LTFE-web-ban-dong-phuc`)

> Tài liệu này được viết bám sát **100% mã nguồn thực tế** trong dự án. Khi giảng viên chỉ vào bất kỳ thư mục, file hay đoạn code nào, bạn có thể bấm `Ctrl + F` theo tên file hoặc tên hàm trong tài liệu này để xem ngay: **luồng chạy, công nghệ, lý do tổ chức thư mục, lý do viết code như vậy và câu trả lời mẫu ngắn gọn**.

---

## MỤC LỤC
1. [Tổng quan công nghệ & Cách chạy hệ thống](#1-tổng-quan-công-nghệ--cách-chạy-hệ-thống)
2. [Kiến trúc thư mục — Tại sao mỗi file lại nằm ở thư mục đó?](#2-kiến-trúc-thư-mục--tại-sao-mỗi-file-lại-nằm-ở-thư-mục-đó)
3. [Điểm khởi chạy & Hệ thống định tuyến (`main.tsx`, `App.tsx`, `src/router/`)](#3-điểm-khởi-chạy--hệ-thống-định-tuyến)
4. [Chi tiết từng chức năng (15 chức năng)](#4-chi-tiết-từng-chức-năng)
   - [4.1. Đăng ký, Đăng nhập, Quên mật khẩu & Quản lý Phiên](#41-đăng-ký-đăng-nhập-quên-mật-khẩu--quản-lý-phiên)
   - [4.2. Tài khoản cá nhân & Sổ địa chỉ giao hàng (Custom Hook `useAddressLocations`)](#42-tài-khoản-cá-nhân--sổ-địa-chỉ-giao-hàng)
   - [4.3. Header Responsive (`NavLink`), Tìm kiếm nhanh & Footer](#43-header-responsive-tìm-kiếm-nhanh--footer)
   - [4.4. Trang chủ (`HomePage`)](#44-trang-chủ-homepage)
   - [4.5. Danh sách sản phẩm, Lọc, Sắp xếp, Phân trang & Tìm kiếm (`ProductsPage`, `SearchPage`)](#45-danh-sách-sản-phẩm-lọc-sắp-xếp-phân-trang--tìm-kiếm)
   - [4.6. Chi tiết sản phẩm, Đặt nhiều size, Giá sỉ & Đánh giá (`ProductDetailPage`)](#46-chi-tiết-sản-phẩm-đặt-nhiều-size-giá-sỉ--đánh-giá)
   - [4.7. Sản phẩm yêu thích (`FavoritesContext`, `FavoritesPage`)](#47-sản-phẩm-yêu-thích)
   - [4.8. Tự thiết kế đồng phục 3D (`DesignPage`, Three.js)](#48-tự-thiết-kế-đồng-phục-3d)
   - [4.9. Giỏ hàng (`CartContext`, `CartPage`) & Ràng buộc đăng nhập](#49-giỏ-hàng--ràng-buộc-đăng-nhập-khi-thanh-toán)
   - [4.10. Trang Thanh toán (`CheckoutPage`)](#410-trang-thanh-toán-checkoutpage)
   - [4.11. Trang Thanh toán Chuyển khoản & VietQR (`PaymentPage`)](#411-trang-thanh-toán-chuyển-khoản--vietqr)
   - [4.12. Thanh toán VNPay Sandbox (Node.js + HMAC SHA512)](#412-thanh-toán-vnpay-sandbox-nodejs--hmac-sha512)
   - [4.13. Quản lý Đơn hàng, Chi tiết đơn & Hủy đơn (`OrdersContext`, `OrdersPage`, `OrderDetailPage`)](#413-quản-lý-đơn-hàng-chi-tiết-đơn--hủy-đơn)
   - [4.14. Chat Khách hàng & Quản trị (WebSocket + Phân quyền Route + Chatbot Widget)](#414-chat-khách-hàng--quản-trị-websocket--phân-quyền-route)
   - [4.15. Liên hệ (`POST`/`DELETE` JSON Server), Hướng dẫn Size & Vải, Chính sách hỗ trợ](#415-liên-hệ-hướng-dẫn-size--vải-chính-sách-hỗ-trợ)
5. [Bộ câu hỏi "hóc búa" giảng viên hay hỏi khi chỉ vào code & Cách trả lời](#5-bộ-câu-hỏi-giảng-viên-hay-hỏi-khi-chỉ-vào-code)

---

## 1. Tổng quan công nghệ & Cách chạy hệ thống

### Công nghệ chính (trong `package.json`)
| Nhóm | Công nghệ / Thư viện | Vai trò trong đồ án |
| :--- | :--- | :--- |
| **Core UI** | **React 18** + **TypeScript** | Xây dựng giao diện theo component, quản lý state (`useState`, `useEffect`, `useRef`, `useContext`) và kiểm tra kiểu dữ liệu chặt chẽ lúc biên dịch (`tsc`). |
| **Build Tool** | **Vite 6** | Dev server khởi động nhanh, hỗ trợ HMR (cập nhật giao diện tức thì không cần F5), cấu hình alias `@` trỏ vào `src/`. |
| **Styling & Icons** | **SCSS (Sass)** + CSS Variables + **Font Awesome 6.5.1** | Viết CSS có biến màu (`_variables.scss`), phân cấp rõ ràng theo bảng màu VERDE (`#FAF9F5`, `#55644E`, `#B86B43`), dùng toàn bộ icon vector từ Font Awesome. |
| **Điều hướng** | **React Router v6** (`react-router-dom`) | Chuyển trang SPA không reload, dùng `NavLink` (active menu), `useParams` (đọc `:id`), `useSearchParams` (giữ bộ lọc trên URL), `Navigate` (chặn quyền truy cập). |
| **Phân trang** | **React Paginate** (`react-paginate`) | Tạo thanh phân trang chuyên nghiệp ở trang Danh sách sản phẩm và Đơn hàng. |
| **Đồ họa 3D** | **Three.js** (`three`) | Dựng mô hình áo 3D cho trang Tự thiết kế (`/tu-thiet-ke`), hỗ trợ đổi màu, gắn logo/chữ, xoay/kéo trực tiếp trên canvas. |
| **Fake REST API** | **JSON Server** + `db.json` (cổng `3001`) | Cung cấp API HTTP thật (`GET`, `POST`, `PATCH`, `DELETE`) cho Sản phẩm, Tài khoản và Phiếu liên hệ; có lớp dự phòng `localStorage`/mock khi tắt server. |
| **Thanh toán VNPay** | **Node.js** (`node:http`, `node:crypto`) — `server/vnpayServer.js` (cổng `3002`) | Dịch vụ ký chữ ký bảo mật **HMAC SHA512** theo chuẩn VNPay v2.1.0, tạo link chuyển sang VNPay Sandbox và xác thực chữ ký khi VNPay trả về. |
| **Chat thời gian thực** | **Node.js + `ws`** — `server/chatServer.js` (cổng `3003`) | WebSocket server gửi/nhận tin nhắn trực tiếp giữa Khách hàng và Quản trị viên theo từng phòng hội thoại. |

### 4 lệnh chạy toàn bộ hệ thống khi demo
```powershell
npm run dev          # Giao diện React (http://localhost:5173)
npm run server       # JSON Server + db.json (http://localhost:3001)
npm run vnpay-server # Dịch vụ ký HMAC SHA512 VNPay (http://localhost:3002)
npm run chat-server  # WebSocket Server Chat (ws://localhost:3003)
```

### Tài khoản mẫu để demo
- **Khách hàng:** `demo@verde.vn` / `123456`
- **Quản trị viên (Admin):** `admin@verde.vn` / `123456`

---

## 2. Kiến trúc thư mục — Tại sao mỗi file lại nằm ở thư mục đó?

Nếu thầy hỏi *"Tại sao em chia thành các thư mục như `pages`, `features`, `components`, `api`, `mock`, `utils`, `types`, `router` mà không viết chung một chỗ?"*, bạn trả lời theo nguyên tắc **Separation of Concerns (Tách biệt trách nhiệm)** kết hợp **Feature-based Architecture** để dễ bảo trì, dễ chia việc trong nhóm và tái sử dụng code:

| Thư mục | Chứa cái gì? | Tại sao lại đặt ở đây? |
| :--- | :--- | :--- |
| **`src/pages/`** | Các thư mục trang hoàn chỉnh ứng với từng đường dẫn URL (`HomePage/`, `ProductsPage/`, `ProductDetailPage/`, `Auth/`, `CartPage/`, `CheckoutPage/`, `PaymentPage/`, `VnpayReturnPage/`, `OrdersPage/`, `OrderDetailPage/`, `ProfilePage/`, `ChatPage/`, `ContactPage/`, `DesignPage/`, `SizeGuidePage/`, `FavoritesPage/`, `SearchPage/`, `PoliciesSupportPage/`). | Mỗi trang được gom gọn thành **1 thư mục riêng** chứa file `.tsx` + `.scss` (và hook chỉ dùng riêng cho trang đó như `ProfilePage/useAddressLocations.ts`). Giúp tìm kiếm nhanh và không bị lẫn lộn file rời rạc. |
| **`src/features/`** | Các module nghiệp vụ riêng biệt (`auth`, `cart`, `favorites`, `orders`, `payment`, `contact`, `guide`, `chatbot`, `shirt-customization`). | Gom chung Context, hằng số nghiệp vụ (`features/orders/orderConstants.ts`, `features/chatbot/chatbotConfig.ts`) và các component chỉ phục vụ riêng cho 1 nghiệp vụ đó. |
| **`src/components/`** | Các UI component dùng chung ở nhiều trang (`Header`, `Footer`, `ProductCard`, `ProductFilters`, `ProductPagination`, `OrderActions`, `PasswordInput`). | Tách ra để tái sử dụng: ví dụ `ProductCard` dùng ở cả Trang chủ, Trang sản phẩm, Tìm kiếm, Yêu thích và Sản phẩm liên quan. |
| **`src/api/`** | Các hàm gọi dữ liệu (`productApi.ts`, `authApi.ts`, `contactApi.ts`, `vnpayApi.ts`, `guideApi.ts`, `paymentApi.ts`, `orderApi.ts`, `homeApi.ts`). | Tách lớp giao tiếp mạng (`fetch`) khỏi giao diện React. Sau này đổi URL từ `localhost:3001` sang backend thật chỉ cần sửa đúng 1 dòng trong `src/api/` mà không phải sửa trang nào. |
| **`src/mock/`** | Toàn bộ dữ liệu mẫu tập trung (`catalogProducts.ts`, `catalogFilters.ts`, `orders.ts`, `users.ts`, `productReviews.ts`, `chatData.ts`, `homeData.ts`, `paymentData.ts`, `guideData.ts`, `contactData.ts`, `addresses.ts`). | Tách sạch dữ liệu mẫu ra khỏi file giao diện cho code ngắn gọn; dùng làm dữ liệu tĩnh (bảng size, vải, FAQ, showroom) và làm **dữ liệu dự phòng (fallback)** khi `json-server` tắt. |
| **`src/router/`** | Quản lý toàn bộ hệ thống đường dẫn (`paths.ts`, `AppRouter.tsx`, `ProtectedChatRoute.tsx`). | Tập trung tất cả route và kiểm tra phân quyền vào một nơi, giúp `App.tsx` gọn sạch và tránh gõ sai chuỗi URL ở nhiều nơi. |
| **`src/utils/`** | Các hàm tiện ích thuần JavaScript/TypeScript không dùng React hook (`cart.ts`, `catalog.ts`, `orders.ts`, `orderActions.ts`, `addresses.ts`, `addressApi.ts`, `userProfile.ts`, `checkout.ts`, `favorites.ts`). | Hàm thuần (pure functions) dễ kiểm tra, tái sử dụng ở cả Context lẫn Page: tính tổng tiền, định dạng `189.000đ`, lọc sản phẩm, kiểm tra tính hợp lệ dữ liệu (`isOrder`). |
| **`src/types/`** | Định nghĩa kiểu TypeScript (`order.ts`, `cart.ts`, `catalog.ts`, `address.ts`, `userProfile.ts`, `chatbot.ts`, `checkout.ts`, `favorites.ts`). | Dùng chung một định nghĩa kiểu trên toàn dự án để TypeScript bắt lỗi ngay khi viết sai tên thuộc tính. |
| **`src/layouts/`** | Khung bố cục dùng chung cho nhóm trang (`AuthLayout.tsx` dùng chung cho Đăng nhập, Đăng ký, Quên mật khẩu). | Tránh lặp lại khung 2 cột (banner giới thiệu bên trái + form bên phải) ở 3 trang Auth bằng `<Outlet />` của React Router. |
| **`src/styles/`** | Biến màu toàn cục (`_variables.scss`), mixins responsive (`_mixins.scss`), reset CSS (`_reset.scss`), style chung (`main.scss`). | Quản lý 1 bảng màu thống nhất VERDE cho toàn bộ website. |
| **`server/`** | Hai server Node.js nhỏ (`vnpayServer.js`, `chatServer.js`). | Nằm ngoài `src/` vì đây là code chạy trên môi trường **Node.js**, không được Vite đóng gói vào bundle trình duyệt (đặc biệt `vnpayServer.js` chứa `VNP_HASH_SECRET` — bí mật không được lộ trên trình duyệt). |
| **`db.json`** | Cơ sở dữ liệu JSON ở thư mục gốc cho `json-server`. | Chứa 3 bảng `users`, `products`, `contacts` để `json-server` tự sinh REST API `GET / POST / PATCH / DELETE`. |

---

## 3. Điểm khởi chạy & Hệ thống định tuyến

### File liên quan
- `src/main.tsx`
- `src/App.tsx`
- `src/router/paths.ts`
- `src/router/AppRouter.tsx`
- `src/router/ProtectedChatRoute.tsx`

### Luồng hoạt động & Giải thích code
1. **`src/main.tsx`**: Bọc toàn bộ ứng dụng theo thứ tự:
   ```tsx
   <BrowserRouter>
     <AuthProvider>
       <FavoritesProvider>
         <CartProvider>
           <OrdersProvider>
             <App />
           </OrdersProvider>
         </CartProvider>
       </FavoritesProvider>
     </AuthProvider>
   </BrowserRouter>
   ```
   - **Tại sao bọc 4 Provider ở `main.tsx`?** Vì bất kỳ trang nào (Header, ProductCard, Checkout, Chat...) cũng cần đọc trạng thái đăng nhập, số lượng giỏ hàng, tim yêu thích và đơn hàng mà không cần truyền props qua nhiều cấp (**tránh Prop Drilling**).
   - **Tại sao `AuthProvider` nằm ngoài cùng?** Vì khi đăng xuất (`logout()`), `AuthProvider` phát sự kiện `window.dispatchEvent(new Event('verde:clear-user-data'))` để `CartProvider` và `FavoritesProvider` lắng nghe và xóa sạch dữ liệu phiên cũ.
2. **`src/App.tsx`**: Chỉ render `<AppRouter />` và `<ChatbotWidget />` (đặt `<ChatbotWidget />` ở ngoài `Routes` để khung chat nổi góc dưới phải luôn xuất hiện trên mọi trang mà không bị reset khi chuyển trang).
3. **`src/router/AppRouter.tsx`**:
   - Có component `ScrollToTop`: dùng `useLocation()` theo dõi `pathname` và `hash`. Mỗi lần đổi trang sẽ tự cuộn lên đầu trang (`window.scrollTo`), còn nếu có `#dia-chi` sẽ cuộn đúng tới phần tử có `id="dia-chi"`.
   - Nhóm 3 trang Auth (`/dang-nhap`, `/dang-ky`, `/quen-mat-khau`) lồng trong `<Route element={<AuthLayout />}>` (Nested Routes).
   - Route cuối `<Route path="*" element={<Navigate to={PATHS.HOME} replace />} />` để bắt mọi URL gõ sai và đưa về Trang chủ.
4. **`src/router/ProtectedChatRoute.tsx`**: Route Guard bảo vệ các trang cần đăng nhập (`/thanh-toan`, `/thanh-toan-b2b`, `/chat`) và trang cần quyền Admin (`/quan-tri/chat`).
   - Nếu `!isAuthenticated`: trả về `<Navigate to={PATHS.LOGIN} replace state={{ from: location.pathname, notice: ... }} />` để đẩy về trang Đăng nhập, đồng thời nhớ lại đường dẫn cũ `from` để sau khi đăng nhập xong quay lại đúng chỗ đó.
   - Nếu `requireAdmin={true}` mà `!isAdmin`: hiển thị màn hình báo không có quyền truy cập kèm nút quay về `/chat` hoặc đăng nhập tài khoản khác.

---

## 4. Chi tiết từng chức năng

### 4.1. Đăng ký, Đăng nhập, Quên mật khẩu & Quản lý Phiên

- **Công nghệ:** React Controlled Forms (`useState`), TypeScript kiểm tra đầu vào, Fetch API gọi JSON Server (`GET /users`, `POST /users`), `localStorage` và `sessionStorage` lưu phiên, React Context (`AuthContext`).
- **File liên quan:**
  - `src/pages/Auth/LoginPage.tsx`, `src/pages/Auth/RegisterPage.tsx`, `src/pages/Auth/ForgotPasswordPage.tsx` (3 màn hình Auth gom gọn vào thư mục `pages/Auth/`).
  - `src/layouts/AuthLayout.tsx` (khung 2 cột dùng chung cho 3 trang Auth → nằm trong `layouts/`).
  - `src/components/PasswordInput.tsx` (ô nhập mật khẩu có nút mắt ẩn/hiện dùng chung ở cả Đăng nhập và Đăng ký → nằm trong `components/`).
  - `src/features/auth/AuthContext.tsx` (quản lý trạng thái đăng nhập toàn cục → nằm trong `features/auth/`).
  - `src/api/authApi.ts` (gọi `fetch` tới `http://localhost:3001/users` → nằm trong `api/`) & `src/mock/users.ts` (chứa tài khoản demo dự phòng `defaultLocalUsers`).
- **Luồng hoạt động:**
  1. **Đăng ký (`RegisterPage.tsx`):** Nhập Họ tên, Email, Mật khẩu, Xác nhận mật khẩu → `handleSubmit` kiểm tra rỗng, kiểm tra định dạng email bằng Regex `/^[^\s@]+@[^\s@]+\.[^\s@]+$/`, kiểm tra mật khẩu `>= 6` ký tự và khớp mật khẩu xác nhận → gọi `registerUserApi()`.
  2. **`registerUserApi()` (`authApi.ts`):** Gửi `GET /users?email=...` kiểm tra trùng email → nếu chưa trùng, gửi `POST /users` lưu tài khoản mới vào `db.json` (mặc định `role: 'customer'`). Nếu `json-server` tắt, tự động bắt lỗi `catch` và lưu vào `localStorage['verde_local_users']`.
  3. **Đăng nhập (`LoginPage.tsx`):** Kiểm tra đầu vào → gọi `loginUserApi()` (`GET /users?email=...` so sánh mật khẩu) → gọi `authContext.login(loggedInUser, rememberMe)`.
  4. **Lưu phiên (`AuthContext.tsx`):**
     - Nếu người dùng tick **"Ghi nhớ đăng nhập" (`rememberMe === true`)**: lưu vào **`localStorage`** (tắt trình duyệt mở lại vẫn còn đăng nhập).
     - Nếu bỏ tick (`rememberMe === false`): lưu vào **`sessionStorage`** (chỉ giữ trong tab hiện tại, đóng tab là tự đăng xuất).
     - Đồng thời lưu thông tin hồ sơ sang `userProfileStorageKey` để trang Tài khoản hiển thị ngay.
  5. **Điều hướng thông minh:** Nếu người dùng bị chặn từ `/thanh-toan` hoặc `/chat`, `LoginPage` đọc `location.state.from` và `location.state.notice`, hiện thông báo màu xanh, đăng nhập xong tự `navigate(redirectFrom, { replace: true })` quay lại đúng trang đó.
  6. **Đăng xuất (`logout()`):** Xóa sạch token trong cả `localStorage` và `sessionStorage`, xóa giỏ hàng/yêu thích/hồ sơ và bắn custom event `'verde:clear-user-data'` để các Context khác dọn sạch state trong RAM.
- **Thầy hay hỏi:**
  - *Tại sao lại dùng cả `localStorage` và `sessionStorage`?* → `localStorage` dùng khi người dùng chọn "Ghi nhớ đăng nhập" (lưu bền vững qua nhiều lần mở trình duyệt), còn `sessionStorage` dùng cho phiên tạm (đóng tab tự mất để bảo mật hơn trên máy công cộng).
  - *Tại sao phải có `event.preventDefault()` trong `handleSubmit`?* → Ngăn hành vi mặc định reload lại toàn bộ trang web của thẻ `<form>` trong HTML để React tự xử lý bất đồng bộ bằng `fetch`.

---

### 4.2. Tài khoản cá nhân & Sổ địa chỉ giao hàng

- **Công nghệ:** React Forms, Fetch API (`PATCH /users/:id` lên JSON Server), Custom Hook (`useAddressLocations`) gọi API hành chính Việt Nam (`provinces.open-api.vn` qua `AbortController`), `localStorage`.
- **File liên quan:**
  - `src/pages/ProfilePage/ProfilePage.tsx` (trang Hồ sơ & Sổ địa chỉ).
  - `src/pages/ProfilePage/useAddressLocations.ts` & `src/utils/addressApi.ts` (Custom Hook tải danh sách Tỉnh/Thành và Phường/Xã — đặt chung trong `ProfilePage/` vì chỉ dùng riêng cho trang này).
  - `src/utils/addresses.ts` & `src/utils/userProfile.ts` (chuẩn hóa, validate và lưu `localStorage`).
- **Luồng hoạt động:**
  1. **Cập nhật thông tin cá nhân:** Khi bấm **Lưu thay đổi**, `ProfilePage` gọi `updateUserProfileApi(userId, payload)` gửi `PATCH http://localhost:3001/users/:id` cập nhật `db.json` (có fallback `localStorage`), sau đó gọi `updateCurrentUser()` trong `AuthContext` để đồng bộ toàn app.
  2. **Sổ địa chỉ & Custom Hook `useAddressLocations(enabled, provinceCode)`:**
     - Chỉ khi form địa chỉ mở (`enabled === true`), hook mới gọi `getAddressProvinces()` lấy danh sách Tỉnh/Thành.
     - Khi người dùng chọn một Tỉnh (`provinceCode` đổi), `useEffect` thứ 2 tự động gọi `getAddressWards(provinceCode)` lấy Phường/Xã tương ứng.
     - **Tại sao trong hook có `AbortController` và `active`?** Nếu người dùng đổi Tỉnh liên tục hoặc đóng form nhanh khi mạng chậm, `cleanup` của `useEffect` sẽ gọi `controller.abort()` để **hủy request cũ** và đặt `active = false` tránh lỗi *race condition* (dữ liệu của tỉnh cũ về sau ghi đè tỉnh mới).
  3. **Liên kết ngược với Thanh toán:** Nếu người dùng bấm "Thêm địa chỉ mới" từ trang `/thanh-toan`, `ProfilePage` nhận `location.state.returnToCheckout === true` và `checkoutDraft` để sau khi thêm địa chỉ xong có thể quay lại `/thanh-toan` mà không mất phương thức thanh toán hay ghi chú đang nhập.

---

### 4.3. Header Responsive, Tìm kiếm nhanh & Footer

- **Công nghệ:** React Router `NavLink` & `useNavigate`, Font Awesome 6, CSS Flexbox/Grid + Media Queries.
- **File liên quan:**
  - `src/components/Header/Header.tsx` & `Header.css`
  - `src/components/Footer/Footer.tsx` & `Footer.css`
- **Giải thích code:**
  - **Tại sao dùng `NavLink` thay cho `Link` ở thanh menu?** Vì `NavLink` tự động cung cấp thuộc tính `isActive` so sánh với URL hiện tại; ta gắn class `header-nav__link--active` khi `isActive === true` để thanh gạch chân tự chạy đúng mục đang đứng (Trang chủ, Sản phẩm, Tự thiết kế, Bảng size & Vải, Liên hệ).
  - **Gợi ý tìm kiếm trực tiếp (`normalizeText`):** Hàm `normalizeText` dùng `.normalize('NFD').replace(/[\u0300-\u036f]/g, '')` để **bỏ dấu tiếng Việt**, giúp gõ `"ao polo"` vẫn tìm ra `"Áo polo đồng phục VERDE"`. Khi nhấn Enter, chuyển sang `/tim-kiem?q=...` bằng `encodeURIComponent(keyword)`.
  - **Biểu tượng Chat thông minh trên Header:** Kiểm tra `authContext.isAdmin`: nếu là Admin trỏ thẳng `/quan-tri/chat` (icon tai nghe), nếu là Khách hàng trỏ `/chat` (icon tin nhắn).
  - **Footer:** Có form đăng ký nhận tin dùng `onSubmit` có `event.preventDefault()` để không làm reload trang và kiểm tra định dạng email hợp lệ.

---

### 4.4. Trang chủ (`HomePage`)

- **Công nghệ:** React `useState` + `useEffect`, Fetch API (`getProductList()`), tái sử dụng `ProductCard`.
- **File liên quan:** `src/pages/HomePage/HomePage.tsx`, `src/pages/HomePage/HomePage.scss`, `src/mock/homeData.ts` (`homeBenefits`, `homeProcessSteps`), `src/api/productApi.ts`.
- **Luồng hoạt động:**
  1. Khởi tạo `productList` ban đầu bằng `catalogProducts` để màn hình hiển thị ngay lập tức không bị nháy trắng.
  2. Trong `useEffect`, gọi `getProductList()` (`GET http://localhost:3001/products`). Khi JSON Server trả về dữ liệu, cập nhật `setProductList(fetchedProducts)`.
  3. Dùng biến cờ `let isActive = true;` và hàm cleanup `return function () { isActive = false; }` để tránh gọi `setState` nếu người dùng đã chuyển sang trang khác trước khi API trả về.
  4. Hiển thị đầy đủ các khối: Hero Banner, 4 Danh mục (bấm vào dẫn sang `/san-pham?category=polo`...), Giá trị thương hiệu, Mẫu đồng phục mới (`slice(0, 4)`), Khối tự thiết kế 3D, Sản phẩm nổi bật (`slice(4, 8)`), Quy trình 4 bước và Liên hệ tư vấn.

---

### 4.5. Danh sách sản phẩm, Lọc, Sắp xếp, Phân trang & Tìm kiếm

- **Công nghệ:** React state, Fetch API (`productApi.ts`), React Router `useSearchParams` (lưu bộ lọc trên URL), **React Paginate** (`react-paginate`).
- **File liên quan:**
  - `src/pages/ProductsPage/ProductsPage.tsx` (trang Cửa hàng chính).
  - `src/pages/SearchPage/SearchPage.tsx` (trang Kết quả tìm kiếm `/tim-kiem?q=...`).
  - `src/components/ProductFilters/ProductFilters.tsx` (thanh lọc màu, chất liệu, mức giá, size, sắp xếp, đổi lưới 2/4 cột).
  - `src/components/ProductPagination/ProductPagination.tsx` (điều khiển phân trang bọc `ReactPaginate`).
  - `src/utils/catalog.ts` (hàm thuần `getCatalogProducts` thực hiện lọc và sắp xếp).
- **Giải thích code & Tại sao viết như vậy:**
  - **Tại sao lưu bộ lọc vào URL bằng `useSearchParams()` thay vì chỉ dùng `useState`?**
    - Khi chọn danh mục `polo`, chất liệu `cotton`, sắp xếp giá tăng dần, trang `2` → URL trở thành `/san-pham?category=polo&material=cotton&sort=price-asc&page=2`.
    - Lợi ích: người dùng bấm **F5 (reload)**, bấm nút **Back** từ trang Chi tiết sản phẩm quay lại, hoặc copy link gửi cho người khác đều **giữ nguyên đúng bộ lọc và đúng trang đang xem**.
  - **Tại sao `ReactPaginate` truyền `forcePage={currentPage - 1}` và cộng `+ 1` trong `handlePageClick`?**
    - Vì thư viện `react-paginate` đánh số trang bắt đầu từ **`0`** (0-indexed), trong khi URL và hiển thị cho người dùng bắt đầu từ **`1`** (1-indexed).
  - **Khi đổi bộ lọc hoặc đổi danh mục**, hàm `updateQueryParams` tự động đặt lại `page: '1'` để tránh trường hợp đang ở trang 3 rồi lọc chỉ còn 2 sản phẩm bị rỗng.

---

### 4.6. Chi tiết sản phẩm, Đặt nhiều size, Giá sỉ & Đánh giá

- **Công nghệ:** React Router `useParams`, Fetch API (`getProductById`, `getRelatedProducts`), CartContext, AuthContext, `localStorage` cho đánh giá.
- **File liên quan:** `src/pages/ProductDetailPage/ProductDetailPage.tsx`, `ProductDetailPage.scss`, `src/mock/productReviews.ts` (`defaultProductReviews`).
- **Luồng hoạt động & Điểm sáng kỹ thuật:**
  1. **Tải dữ liệu theo ID trên URL:** Lấy `productId = Number(params.id)` → gọi `getProductById(productId)` (`GET /products/:id`) và `getRelatedProducts(category, id)` (`GET /products?category=...`).
  2. **Bảng giá sỉ tự động theo số lượng (`buildPriceTiers`):**
     - Tự tính 4 bậc giá: `1–19 áo` (giá gốc), `20–49 áo` (-10%), `50–99 áo` (-15%), `100+ áo` (-20%).
     - Tự động chọn bậc `activeTier` dựa trên **tổng số lượng cộng dồn của tất cả các size** (`totalQuantity`).
  3. **Logic đặt nhiều size cùng lúc (gọn 2 hàng):**
     - State `sizeQuantities: Record<string, number>` khởi tạo tất cả size bằng `0` (`{ S: 0, M: 0, L: 0, XL: 0, XXL: 0 }`).
     - Hàng 1 hiển thị các nút size gọn gàng; size nào có số lượng `> 0` hiện chấm badge số lượng.
     - Hàng 2 chỉ có **1 bộ chỉnh số lượng** (`- / input / +` và `+10 / +20 / +50`) tác động vào `activeSize` đang chọn.
     - Hàng 3 hiển thị các chip tóm tắt (`M × 10`, `L × 15`) có nút `×` xóa nhanh.
     - Khi bấm **Thêm vào giỏ hàng** hoặc **Mua ngay**, vòng lặp gom tất cả các size có `qty > 0` thành mảng `entriesToAdd` và gọi `cartContext.addItems(entriesToAdd)` để đưa đầy đủ từng size vào giỏ hàng cùng 1 lúc.
  4. **Chức năng Đánh giá sản phẩm:**
     - Lưu danh sách đánh giá theo từng sản phẩm trong `localStorage['verde_product_reviews_' + productId]`.
     - Tính lại điểm trung bình (`averageRating`) động và đồng bộ ngay cả ở phần đầu trang lẫn khối Đánh giá.
     - Hỗ trợ chọn 1–5 sao (hover + click), tự điền tên nếu đã đăng nhập, kiểm tra hợp lệ (`>= 5` ký tự), và **lọc danh sách theo số sao** (`Tất cả`, `5 sao` → `1 sao`).

---

### 4.7. Sản phẩm yêu thích

- **Công nghệ:** React Context (`FavoritesContext`), `localStorage`.
- **File liên quan:** `src/features/favorites/FavoritesContext.tsx`, `src/utils/favorites.ts`, `src/pages/FavoritesPage/FavoritesPage.tsx`.
- **Luồng hoạt động:**
  - Ở bất kỳ `ProductCard` nào, bấm icon trái tim gọi `toggleFavorite(product)`.
  - Nếu sản phẩm đã có trong mảng `favorites` → loại bỏ; nếu chưa có → thêm vào mảng, `useEffect` tự ghi xuống `localStorage['verde-favorites']` và số đếm trên Header cập nhật tức thì.

---

### 4.8. Tự thiết kế đồng phục 3D

- **Công nghệ:** **Three.js** (WebGL 3D), **Dynamic Import** (Code Splitting), HTML5 Canvas 2D (chụp ảnh thumbnail), `localStorage` (tự lưu bản nháp).
- **File liên quan:**
  - `src/pages/DesignPage/DesignPage.tsx` (giao diện điều khiển thiết kế, đã viết theo phong cách code cơ bản rõ ràng).
  - `src/features/shirt-customization/ShirtPreview.tsx` (component khung hiển thị 3D & bắt sự kiện kéo chuột `PointerEvent`).
  - `shirtScene.ts` & `shirtShape.ts` (dựng khối 3D áo thun/polo/khoác bằng Three.js, ánh sáng, camera, texture).
  - `shirtLogos.ts`, `LogoTextEditor.tsx`, `shirtModels.ts`, `designDraft.ts` (quản lý logo/chữ, tải ảnh PNG/JPG/WebP tối đa 5MB, lưu bản nháp).
- **Luồng hoạt động & Giải thích code:**
  1. **Tại sao trong `ShirtPreview.tsx` viết `const { createShirtScene } = await import('./shirtScene')` (Dynamic Import)?**
     - Vì thư viện `three` nặng ~568 kB. Dùng `import()` động giúp Vite tách thành file chunk riêng (`shirtScene-*.js`), **chỉ tải khi người dùng thật sự vào trang `/tu-thiet-ke`** → giúp Trang chủ và các trang khác tải cực nhanh.
  2. **Tự động lưu bản nháp (`designDraft.ts`):** Mọi thay đổi phom áo, màu, logo, số lượng đều được `useEffect` lưu tự động vào `localStorage` (trừ khi đang ở chế độ `isEditing` sửa 1 món trong giỏ).
  3. **Chụp ảnh mẫu 3D đưa vào giỏ hàng (`handleAddToCart`):** Tạo 1 `<canvas>` tạm kích thước `180x180`, vẽ hình hiện tại từ `previewCanvasRef.current` lên và xuất ra chuỗi base64 bằng `thumbnailCanvas.toDataURL()` để làm ảnh đại diện hiển thị ngay trong Giỏ hàng và Đơn hàng.
  4. **Chế độ chỉnh sửa từ Giỏ hàng:** Khi bấm "Chỉnh sửa" ở Giỏ hàng, `CartPage` truyền `state={{ itemId: item.id }}`. `DesignPage` nạp lại đúng cấu hình mẫu áo đó và khi lưu sẽ gọi `cartContext.replaceItem(cartItem.id, cartEntries)` thay vì thêm dòng trùng lặp.

---

### 4.9. Giỏ hàng & Ràng buộc đăng nhập khi thanh toán

- **Công nghệ:** React Context (`CartContext`), `useRef` đồng bộ, `localStorage`, React Router `useNavigate`.
- **File liên quan:** `src/features/cart/CartContext.tsx`, `src/utils/cart.ts`, `src/pages/CartPage/CartPage.tsx`.
- **Giải thích code:**
  - **Tại sao trong `CartContext.tsx` có cả `useState(items)` lẫn `itemsRef = useRef(items)`?**
    - `items` dùng để React render lại giao diện, còn `itemsRef.current` luôn giữ mảng giỏ hàng mới nhất tức thì ngay cả khi nhiều hàm cập nhật giỏ hàng được gọi liên tiếp trong cùng 1 tick, tránh đọc nhầm state cũ (*stale state*).
  - **Gộp sản phẩm trùng biến thể (`utils/cart.ts`):** Mỗi dòng giỏ hàng được định danh theo `productId + color + size + shirtLogos`. Nếu thêm đúng sản phẩm, màu, size đã có → tự cộng dồn `quantity`; nếu khác size/màu → tạo dòng mới riêng biệt.
  - **Ràng buộc đăng nhập khi bấm Thanh toán (`CartPage.tsx` & `AppRouter.tsx`):**
    - Trong `CartPage.tsx`, hàm `handleProceedToCheckout()` kiểm tra `authContext.isAuthenticated`: nếu chưa đăng nhập sẽ điều hướng sang `/dang-nhap` kèm `state={{ from: PATHS.CHECKOUT, notice: ... }}`.
    - Đồng thời ở tầng định tuyến `AppRouter.tsx`, cả `/thanh-toan` và `/thanh-toan-b2b` đều được bọc bằng `ProtectedChatRoute` để người dùng dù gõ thẳng URL trên thanh địa chỉ cũng vẫn bị chặn bắt đăng nhập.

---

### 4.10. Trang Thanh toán (`CheckoutPage`)

- **Công nghệ:** HTML5 `<dialog>` modal (`useRef<HTMLDialogElement>`), `useCart`, `useOrders`, `useAuth`, `createVnpayPaymentUrl`.
- **File liên quan:** `src/pages/CheckoutPage/CheckoutPage.tsx`, `CheckoutPage.scss`, `src/features/orders/orderConstants.ts`, `src/utils/checkout.ts`.
- **Luồng hoạt động:**
  1. Tải danh sách địa chỉ giao hàng từ `localStorage` (có lắng nghe sự kiện `focus` và `storage` của `window` để tự cập nhật nếu người dùng vừa thêm địa chỉ ở tab khác).
  2. Tính phí vận chuyển tự động: miễn phí (`0đ`) nếu `totalPrice >= 500000`, ngược lại tính `30.000đ`.
  3. Cho chọn 1 trong 3 phương thức:
     - **Thanh toán khi nhận hàng (`cod`)**
     - **Chuyển khoản ngân hàng (`bank_transfer`)**
     - **Thanh toán VNPay Sandbox (`vnpay`)**
  4. Bấm **Tiếp tục xác nhận đơn hàng** → mở hộp thoại `<dialog>` xem lại toàn bộ thông tin (dùng `reviewRef.current?.showModal()` chuẩn HTML5 hỗ trợ ESC và accessibility).
  5. Khi bấm **Xác nhận đặt hàng (`handleConfirmOrder`)**:
     - Tạo đối tượng `Order` đầy đủ theo chuẩn kiểu `Order` (mã đơn `VD-YYYYMMDD-XXXX`, danh sách `items`, `statusHistory` bắt đầu bằng `'pending'`, `subtotal`, `shippingFee`, `totalAmount`).
     - Nếu là **`vnpay`**: gọi `createVnpayPaymentUrl(...)` lên Node.js server trước → nhận được `paymentUrl` thành công mới lưu đơn (`addOrder`), xóa giỏ (`clearCart`) và chuyển hướng `window.location.href = vnpayResult.paymentUrl` (làm theo thứ tự này để nếu server VNPay chưa bật thì khách không bị mất giỏ hàng!).
     - Nếu là **`bank_transfer`**: lưu đơn → xóa giỏ → chuyển sang `/thanh-toan-b2b` truyền `state: { order: savedOrder }`.
     - Nếu là **`cod`**: lưu đơn → xóa giỏ → chuyển thẳng sang chi tiết đơn `/don-hang/:orderId`.

---

### 4.11. Trang Thanh toán Chuyển khoản & VietQR

- **Công nghệ:** React state & effects, Clipboard API (`navigator.clipboard.writeText`), QR API, `useLocation` nhận dữ liệu đơn thật.
- **File liên quan:** `src/pages/PaymentPage/PaymentPage.tsx`, `src/mock/paymentData.ts` (`paymentMethodOptions`, `mockPaymentOrder`), `src/features/payment/components/` (`PaymentProgress.tsx`, `PaymentOptionSelect.tsx`, `PaymentMethodSelect.tsx`, `BankTransferDetails.tsx`, `OrderSummarySidebar.tsx`).
- **Luồng hoạt động:**
  - Nếu đi từ `/thanh-toan` sang, hàm `convertOrderToPaymentOrder(incomingOrder)` tự động chuyển đơn hàng thật sang cấu trúc hiển thị thanh toán (hỗ trợ chọn **Cọc 37.5%** hoặc **Thanh toán toàn bộ 100%**). Nếu mở trực tiếp URL, tải dữ liệu mẫu qua `getPaymentOrder()`.
  - `BankTransferDetails.tsx` hiển thị đồng hồ đếm ngược giữ kho vải (`setInterval` có `clearInterval` dọn dẹp), 3 nút **Sao chép** (Số tài khoản, Số tiền, Nội dung chuyển khoản), chuyển đổi tab Tài khoản / VietQR và tạo mã QR động theo đúng số tiền đang chọn.
  - Khi bấm **Tôi đã chuyển khoản**: cập nhật đơn trong `OrdersContext` sang `status: 'processing'`, `paymentStatus: 'paid'`, `paidAt: nowIso` và hiển thị thẻ xác nhận thành công.

---

### 4.12. Thanh toán VNPay Sandbox (Node.js + HMAC SHA512)

- **Công nghệ:** React Fetch API (`vnpayApi.ts`), dịch vụ Node.js thuần (`node:http`, `node:crypto`, `node:url`) chạy ở cổng `3002`, thuật toán ký bảo mật **HMAC SHA512**, VNPay Sandbox v2.1.0.
- **File liên quan:**
  - `server/vnpayServer.js` (Server Node.js ký & xác thực HMAC SHA512).
  - `src/api/vnpayApi.ts` (Hàm React gọi `POST /api/vnpay/create-payment-url` và `GET /api/vnpay/verify-return`).
  - `src/pages/VnpayReturnPage/VnpayReturnPage.tsx` (Trang nhận kết quả VNPay trả về tại route `/thanh-toan/vnpay-return`).
- **Luồng hoạt động từng bước:**
  1. Từ `/thanh-toan`, React gọi `createVnpayPaymentUrl({ orderCode, amount, orderInfo })` gửi `POST` sang `http://localhost:3002/api/vnpay/create-payment-url`.
  2. **`server/vnpayServer.js` xử lý:**
     - Tạo danh sách tham số chuẩn VNPay v2.1.0 (`vnp_Version: '2.1.0'`, `vnp_Command: 'pay'`, `vnp_TmnCode`, `vnp_TxnRef`, `vnp_Amount: amount * 100` — *nhân 100 theo quy định VNPay để khử số thập phân*, `vnp_CreateDate` theo múi giờ Việt Nam GMT+7, `vnp_ExpireDate` +15 phút, `vnp_ReturnUrl`).
     - Sắp xếp toàn bộ key theo thứ tự bảng chữ cái A-Z và mã hóa URL (thay `%20` thành `+`) trong hàm `sortAndEncodeParams()`.
     - Dùng `crypto.createHmac('sha512', VNP_HASH_SECRET).update(Buffer.from(signData, 'utf-8')).digest('hex')` tạo chữ ký `vnp_SecureHash`.
     - Ghép thành link đầy đủ `https://sandbox.vnpayment.vn/paymentv2/vpcpay.html?...&vnp_SecureHash=...` và trả về JSON cho React.
  3. Trình duyệt chuyển hướng người dùng sang cổng **VNPay Sandbox** để nhập thẻ test (NCB `9704198526191432198`, OTP `123456`).
  4. Thanh toán xong, VNPay chuyển ngược trình duyệt về `http://localhost:5173/thanh-toan/vnpay-return?vnp_Amount=...&vnp_ResponseCode=00&vnp_SecureHash=...`.
  5. **`VnpayReturnPage.tsx`** đọc `location.search` và gọi `GET http://localhost:3002/api/vnpay/verify-return?...`.
  6. **`server/vnpayServer.js`** tách `vnp_SecureHash` ra, tính lại HMAC SHA512 từ các tham số `vnp_*` còn lại rồi so sánh.
  7. Nếu chữ ký hợp lệ **và** `vnp_ResponseCode === '00'`: `VnpayReturnPage` tìm đúng đơn hàng trong `OrdersContext` bằng `getOrderByCode(verifyData.orderCode)` và tự cập nhật sang `status: 'processing'`, `paymentStatus: 'paid'`, hiển thị biên lai thành công.
- **Thầy hay hỏi:**
  - *Tại sao không ký HMAC SHA512 luôn trong code React mà phải tách ra `server/vnpayServer.js`?* → Vì mã bí mật `VNP_HASH_SECRET` tuyệt đối không được để ở code trình duyệt (người dùng mở F12 sẽ thấy và có thể tự giả mạo chữ ký giao dịch thành công). Ngoài ra module `node:crypto` chạy chuẩn trên Node.js.
  - *Tại sao `vnp_Amount` phải nhân 100?* → Quy định bắt buộc của tài liệu tích hợp VNPay API v2.1.0 (ví dụ `250.000đ` truyền `25000000`).

---

### 4.13. Quản lý Đơn hàng, Chi tiết đơn & Hủy đơn

- **Công nghệ:** React Context (`OrdersContext`), TypeScript Type Guards (`isOrder`), `localStorage`, `ReactPaginate`.
- **File liên quan:** `src/features/orders/OrdersContext.tsx`, `src/features/orders/orderConstants.ts`, `src/utils/orders.ts`, `src/utils/orderActions.ts`, `src/pages/OrdersPage/OrdersPage.tsx`, `src/pages/OrderDetailPage/OrderDetailPage.tsx`, `src/components/OrderActions/OrderActions.tsx`.
- **Giải thích code:**
  - **Kiểm tra dữ liệu chặt bằng hàm `isOrder()` (`utils/orders.ts`):** Khi đọc đơn từ `localStorage` hoặc thêm/cập nhật đơn, `isOrder()` kiểm tra đủ mọi trường (mã đơn, tổng tiền khớp `subtotal + shippingFee - discountAmount`, lịch sử trạng thái hợp lệ, không bị sửa tay bậy bạ trong DevTools).
  - **Lọc, tìm kiếm & phân trang (`OrdersPage.tsx`):** Lọc theo tab trạng thái (`Tất cả`, `Chờ xác nhận`, `Đang xử lý`, `Đang giao`, `Đã giao`, `Đã hủy`), tìm theo mã đơn hoặc tên sản phẩm (bỏ dấu tiếng Việt), sắp xếp đơn mới nhất lên đầu.
  - **Hủy đơn hàng (`OrderActions.tsx` & `cancelOrder`):** Chỉ cho phép hủy khi đơn đang ở trạng thái hợp lệ (như `pending`), yêu cầu nhập lý do hủy, ghi thêm 1 mốc vào `statusHistory` và lưu `cancelledAt`, `cancellationReason`.

---

### 4.14. Chat Khách hàng & Quản trị (WebSocket + Phân quyền Route)

- **Công nghệ:** **WebSocket API** (trình duyệt `new WebSocket('ws://localhost:3003')`), Node.js WebSocket server dùng thư viện `ws` (`server/chatServer.js`), React Router Route Guard (`ProtectedChatRoute`), `localStorage` fallback.
- **File liên quan:**
  - `server/chatServer.js` (WebSocket server quản lý phòng theo email khách hàng).
  - `src/router/ProtectedChatRoute.tsx` (kiểm tra đăng nhập & quyền `admin`).
  - `src/pages/ChatPage/ChatPage.tsx` & `ChatPage.scss` (dùng chung cho cả `/chat` với `mode="customer"` và `/quan-tri/chat` với `mode="admin"`) & `src/mock/chatData.ts` (`chatQuickSuggestions`, `createDefaultChatRooms`).
  - `src/features/chatbot/chatbotConfig.ts` & `src/features/chatbot/components/` (`ChatbotWidget.tsx`, `ChatPanel.tsx`, `ChatInput.tsx`, `ChatMessage.tsx` — khung chat nổi góc dưới phải nối chung WebSocket `ws://localhost:3003`).
- **Luồng hoạt động:**
  1. **Kiểm tra quyền bằng React Router:**
     - Vào `/chat`: chưa đăng nhập → đẩy về `/dang-nhap`.
     - Vào `/quan-tri/chat`: chưa đăng nhập → đẩy về `/dang-nhap`; đã đăng nhập nhưng là khách hàng (`role !== 'admin'`) → chặn lại ở màn hình *"Không có quyền truy cập trang Quản trị"*.
  2. **Giao thức tin nhắn JSON qua WebSocket:**
     - Khi mở kết nối (`socket.onopen`), client gửi `{ type: 'join', role, userEmail, userName, roomId }`.
     - Server lưu mỗi khách thành 1 phòng (`rooms = new Map()` theo `roomId = email`), gửi trả lại lịch sử `{ type: 'history', roomId, messages }` và nếu là Admin thì gửi thêm danh sách tất cả phòng `{ type: 'room_list', rooms }`.
     - Khi một bên gửi `{ type: 'send_message', roomId, senderRole, senderName, content }`, server thêm tin nhắn mới vào phòng và **broadcast tức thì** `{ type: 'new_message', roomId, message }` cho đúng phòng khách hàng đó + tất cả Admin đang online.
     - Khi Admin bấm chọn phòng khác ở cột trái, gửi `{ type: 'select_room', roomId }` để server trả về lịch sử phòng tương ứng.
  3. **Khung "Chat cùng VERDE" góc dưới phải (`ChatPanel.tsx`):** Nối trực tiếp vào cùng `ws://localhost:3003`, hỗ trợ cả khách chưa đăng nhập (tự cấp mã tạm `khach-xxxx@verde.guest` lưu trong `sessionStorage`) để nhắn tin trực tiếp với Admin ở `/quan-tri/chat`.
  4. **Chế độ dự phòng cục bộ:** Nếu chưa bật `npm run chat-server`, `socket.onerror`/`onclose` chuyển sang đọc/ghi `localStorage['verde_realtime_chat_rooms']` và lắng nghe sự kiện `window.addEventListener('storage', ...)` để đồng bộ tin nhắn giữa các tab.
- **Thầy hay hỏi:**
  - *Tại sao Chat lại dùng WebSocket mà không dùng `fetch` HTTP thường?* → Vì HTTP theo cơ chế hỏi–đáp một chiều (client phải liên tục gọi lại/polling rất tốn tài nguyên), còn **WebSocket** giữ 1 kết nối hai chiều (full-duplex) liên tục giúp server đẩy tin nhắn mới (`new_message`) về client **ngay lập tức theo thời gian thực**.
  - *Tại sao trong `ChatPage.tsx` phải tạo `activeRoomRef` bên cạnh state `activeRoomId`?* → Vì callback `socket.onmessage` được đăng ký 1 lần trong `useEffect`. Nếu đọc trực tiếp biến state `activeRoomId` bên trong `onmessage` sẽ bị dính giá trị cũ (*closure stale state*), nên dùng `activeRoomRef.current` để luôn biết chính xác Admin đang mở phòng nào.

---

### 4.15. Liên hệ, Hướng dẫn Size & Vải, Chính sách hỗ trợ

1. **Trang Liên hệ (`/lien-he`):**
   - **File:** `src/pages/ContactPage/ContactPage.tsx`, `src/features/contact/components/` (`ContactForm.tsx`, `ShowroomMap.tsx`, `ContactFaq.tsx`), `src/api/contactApi.ts`.
   - **Điểm kỹ thuật:**
     - `ContactForm` tự động điền thông tin từ `useAuth().currentUser`, kiểm tra số điện thoại (10–11 chữ số) và email hợp lệ.
     - Khi gửi gọi `submitContactRequest()` → **`POST http://localhost:3001/contacts`** (sinh mã phiếu `LH-YYYY-XXXX`, có fallback `localStorage`).
     - Hiển thị danh sách yêu cầu đã gửi gần đây kèm nút xóa gọi `deleteContactRequest()` → **`DELETE http://localhost:3001/contacts/:id`** (hoàn thiện đủ 4 phương thức CRUD `GET / POST / PATCH / DELETE` trên JSON Server trong toàn đồ án!).
     - `ShowroomMap` đổi qua lại giữa các chi nhánh showroom và cập nhật bản đồ Google Maps `<iframe>`; `ContactFaq` đóng/mở câu hỏi theo kiểu Accordion.

2. **Trang Hướng dẫn chọn Size & Bảng màu vải (`/huong-dan-size`):**
   - **File:** `src/pages/SizeGuidePage/SizeGuidePage.tsx`, `src/features/guide/components/` (`SizeCalculator.tsx`, `SizeTable.tsx`, `HowToMeasure.tsx`, `FabricGuide.tsx`), `src/api/guideApi.ts`, `src/mock/guideData.ts`.
   - **Luồng hoạt động:** Chuyển đổi 3 tab (*Bảng size & Tính size*, *Bảng màu chất liệu vải*, *Xem tất cả*). Trong đó `SizeCalculator` nhận giới tính, chiều cao (`cm`), cân nặng (`kg`) và gọi hàm `calculateRecommendedSize()` tính ra size gợi ý tức thì.

3. **Trang Chính sách & Hỗ trợ (`/chinh-sach-ho-tro`):**
   - **File:** `src/pages/PoliciesSupportPage/PoliciesSupportPage.tsx`.
   - Hiển thị các chính sách bảo hành, đổi trả, giao hàng, bảo mật (liên kết trực tiếp từ các mục dưới Footer), có cuộn mượt tới từng mục theo `#hash`.

---

## 5. Bộ câu hỏi giảng viên hay hỏi khi chỉ vào code

| Câu hỏi của giảng viên | Cách trả lời ngắn gọn, ghi điểm |
| :--- | :--- |
| **1. Em dùng `json-server` hay `localStorage`? Có phải Backend không?** | Đồ án là Frontend, không tự xây Backend phức tạp. Em dùng `json-server + db.json` làm **Fake REST API** (đủ `GET / POST / PATCH / DELETE`) cho dữ liệu chính (Sản phẩm, Tài khoản, Liên hệ), kết hợp `localStorage`/`sessionStorage` cho dữ liệu phiên phía người dùng (Giỏ hàng, Yêu thích, Đơn hàng, Đánh giá, Bản nháp 3D). Ngoài ra có lớp **fallback tự động** nên dù tắt `json-server` hoặc deploy tĩnh, web vẫn chạy không bị lỗi. |
| **2. Tại sao vẫn cần cả `db.json` lẫn thư mục `src/mock/`?** | `db.json` phục vụ cho `json-server` chạy HTTP thật (`fetch` tới cổng `3001`), còn `src/mock/` chứa dữ liệu tĩnh ít thay đổi (bảng size, chất liệu vải, FAQ, showroom) và làm dữ liệu dự phòng khi `json-server` tắt. |
| **3. Tại sao trong `useEffect` em hay viết `let isActive = true` rồi `return () => { isActive = false }`?** | Để chống lỗi cập nhật state trên component đã unmount (*memory leak / race condition*) khi người dùng chuyển trang nhanh trước lúc `fetch` trả kết quả về. |
| **4. Tại sao trong `useAddressLocations.ts` có `AbortController`?** | Để chủ động **hủy hẳn request HTTP đang chạy dở** khi người dùng đóng form hoặc đổi sang tỉnh khác, tránh tốn băng thông và tránh dữ liệu cũ ghi đè dữ liệu mới. |
| **5. Tại sao dùng `encodeURIComponent(...)` khi ghép URL?** | Để mã hóa an toàn các ký tự đặc biệt (dấu cách, tiếng Việt, ký tự `&`, `?`, `/`) trước khi đưa lên query string URL (ví dụ tìm kiếm `/tim-kiem?q=...` hay gọi `/users?email=...`), tránh làm hỏng cấu trúc URL. |
| **6. Tại sao bấm `Ctrl + F5` hoặc gửi link trang Sản phẩm cho người khác mà bộ lọc không bị mất?** | Vì em không chỉ lưu bộ lọc trong `useState` mà đồng bộ trực tiếp lên URL thông qua hook **`useSearchParams`** của React Router (`/san-pham?category=...&material=...&sort=...&page=...`). |
| **7. Làm sao đảm bảo bảo mật cho thanh toán VNPay và phân quyền trang Chat?** | (1) Khóa bí mật `VNP_HASH_SECRET` và việc ký/xác thực **HMAC SHA512** được đặt ở `server/vnpayServer.js` (Node.js) chứ không để lộ trên trình duyệt. (2) Trang `/chat`, `/quan-tri/chat`, `/thanh-toan` được bọc bởi **`ProtectedChatRoute`** kiểm tra `isAuthenticated` và `isAdmin` từ `AuthContext` trước khi render. |
| **8. Tại sao khi test Chat giữa Khách hàng và Admin cần mở 1 cửa sổ thường + 1 cửa sổ Ẩn danh?** | Vì 2 tab thường trên cùng trình duyệt dùng chung `localStorage`. Nếu cùng lưu phiên bằng `localStorage`, đăng nhập Admin ở tab 2 sẽ ghi đè phiên Khách hàng ở tab 1; mở cửa sổ Ẩn danh sẽ tách biệt hoàn toàn kho lưu trữ của 2 người dùng. |
| **9. Trong `DesignPage`, làm sao trang chủ không bị chậm dù có dùng thư viện 3D `Three.js`?** | Vì em dùng **Dynamic Import** (`await import('./shirtScene')`) trong `ShirtPreview.tsx`, nhờ đó Vite tách `Three.js` thành file chunk riêng và chỉ tải xuống khi người dùng mở trang `/tu-thiet-ke`. |
| **10. Em quản lý CSS và màu sắc toàn trang bằng cách nào?** | Em dùng SCSS kết hợp CSS Custom Properties (`:root`) tập trung trong `src/styles/_variables.scss` và `src/styles/main.scss` theo bảng màu VERDE (`#FAF9F5` nền kem, `#55644E` xanh rêu chủ đạo, `#262925` chữ đậm, `#B86B43` điểm nhấn cam đất) để toàn bộ hơn 20 trang đồng bộ về nhận diện. |

---

## 6. Bộ Quy Tắc Vàng & Dấu Hiệu Đọc Code Nhanh Trong Toàn Dự Án

Khi thầy chỉ vào bất kỳ file nào, bạn chỉ cần soi nhanh theo **6 nhóm dấu hiệu** này là đọc ra ngay dòng code đó đang làm việc gì:

### 6.1. Phân biệt nguồn dữ liệu (API vs WebSocket vs Storage vs Mock)
| Nhìn thấy trong code | Nghĩa là gì? |
| :--- | :--- |
| `import ... from '@/api'` + `await ...()` hoặc `.then(...)` | **Gọi API (`fetch`)** tới JSON Server (`localhost:3001`) hoặc VNPay Server (`localhost:3002`). |
| `new WebSocket('ws://localhost:3003')`, `socket.send()`, `socket.onmessage` | **Kết nối WebSocket** gửi/nhận tin nhắn Chat thời gian thực. |
| `localStorage.getItem` / `setItem` / `removeItem` | **Đọc/ghi bộ nhớ trình duyệt** (tắt trình duyệt mở lại vẫn còn). |
| `sessionStorage.getItem` / `setItem` | **Lưu tạm theo tab** (đóng tab tự mất — dùng khi bỏ tick "Ghi nhớ đăng nhập"). |
| `import ... from '@/mock/...'` | **Đọc dữ liệu mẫu tĩnh** hoặc dữ liệu dự phòng khi server tắt. |

### 6.2. Nhận diện React Hooks (Cứ bắt đầu bằng `use...` là Hook)
| Nhìn thấy trong code | Nghĩa là gì? |
| :--- | :--- |
| `const [abc, setAbc] = useState(...)` | Biến trạng thái; hễ gọi `setAbc(...)` là **giao diện tự vẽ lại**. |
| `useEffect(() => { ... }, [])` | Chạy **1 lần duy nhất** khi vừa mở trang (thường để tải API hoặc đổi tiêu đề tab). |
| `useEffect(() => { ... }, [x])` | Tự chạy lại **mỗi khi biến `x` thay đổi** (ví dụ đổi `productId`, đổi `items` để lưu `localStorage`). |
| `useRef(...)` | Giữ tham chiếu tới thẻ HTML (`<dialog>`, `<canvas>`, `<input>`) hoặc giữ giá trị mới nhất không gây render lại (`itemsRef`, `activeRoomRef`). |
| `useAuth()`, `useCart()`, `useFavorites()`, `useOrders()` | Lấy dữ liệu **dùng chung toàn web** từ 4 Context trong `src/features/`. |

### 6.3. Nhận diện Điều hướng & Phân quyền (React Router)
| Nhìn thấy trong code | Nghĩa là gì? |
| :--- | :--- |
| `<Link to="...">` | Chuyển trang SPA không reload. |
| `<NavLink to="...">` | Chuyển trang + tự biết đang đứng ở trang đó (`isActive`) để sáng gạch chân menu. |
| `navigate('/...')` | Chuyển trang bằng code sau khi xử lý xong (đăng nhập, đặt hàng...). |
| `useParams()` | Lấy tham số động trên URL (ví dụ `/san-pham/3` → `id = 3`). |
| `useSearchParams()` | Đọc & ghi bộ lọc trên URL (`?category=polo&sort=price-asc&page=2`). |
| `useLocation()` | Đọc URL hiện tại và dữ liệu truyền ngầm `location.state` giữa 2 trang. |
| `<Navigate to={PATHS.LOGIN} replace />` | Chặn truy cập và tự đá về trang Đăng nhập (trong `ProtectedChatRoute`). |

### 6.4. Quy ước đặt tên hàm & biến trong đồ án
| Tiền tố tên | Ý nghĩa | Ví dụ trong dự án |
| :--- | :--- | :--- |
| `handle...` | Hàm chạy khi người dùng bấm nút / gõ phím / gửi form | `handleSubmit`, `handleAddToCart`, `handleConfirmOrder` |
| `is...` / `has...` | Biến đúng/sai (`true` / `false`) | `isAuthenticated`, `isAdmin`, `isLoading`, `hasDraftError` |
| `get...` / `load...` | Hàm đọc / tìm / lấy dữ liệu | `getProductList`, `loadSavedAddresses`, `getOrderById` |
| `format...` | Hàm đổi dữ liệu thô sang chữ đẹp để hiện lên màn hình | `formatCartPrice` (`189000` → `189.000đ`), `formatOrderDate` |
| `interface` / `type` | Khuôn kiểu dữ liệu TypeScript (kiểm tra lỗi lúc viết code) | `Order`, `UserAccount`, `VerifyVnpayReturnResponse` |

### 6.5. Năm mẫu code "bảo vệ an toàn" hay gặp
1. `event.preventDefault()` → Chặn thẻ `<form>` tải lại trang.
2. `try { ... } catch { ... } finally { ... }` → Bắt lỗi mạng/dữ liệu để web không bị trắng trang; `finally` luôn chạy cuối cùng để tắt trạng thái loading.
3. `let isActive = true; ... return () => { isActive = false; }` → Không cập nhật state nếu người dùng đã rời khỏi trang trước khi API trả về.
4. `new AbortController()` + `controller.abort()` → Hủy request mạng cũ đang chạy dở khi đổi lựa chọn nhanh.
5. `encodeURIComponent(...)` → Mã hóa ký tự tiếng Việt / `@` / dấu cách an toàn trước khi ghép lên URL.

### 6.6. Phím tắt VS Code cực hữu ích khi bảo vệ
- **Giữ `Ctrl` + click chuột trái** vào tên bất kỳ hàm nào → nhảy thẳng tới file định nghĩa hàm đó để xem nó chạy `fetch`, `localStorage` hay tính toán gì.
- **`Alt` + mũi tên trái (`←`)** → quay ngược lại đúng vị trí code vừa đứng.
