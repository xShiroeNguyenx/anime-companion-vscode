<!-- Source of truth: ../README.md — keep sections in sync when editing. -->

# 🌸 Anime Companion for VS Code

> **Ngôn ngữ**: [English](../README.md) · **Tiếng Việt** · [日本語](README.ja.md)

> Một bạn đồng hành Live2D dễ thương ngự ngay trong VS Code, phản ứng theo lúc bạn code: lỗi, save, commit, build, debug, Pomodoro… **và giờ có thể chat với bạn** qua GitHub Copilot hoặc API key của bạn (Anthropic / OpenAI / Gemini / xAI / DeepSeek / OpenRouter / Ollama).

[![GitHub Sponsors](https://img.shields.io/badge/Sponsor-GitHub-ea4aaa?style=for-the-badge&logo=githubsponsors)](https://github.com/sponsors/xShiroeNguyenx)

> ⚠️ **Experimental — v0.5.x.** Đây là bản early-access. API, settings, và behavior có thể thay đổi giữa các minor version trước khi đạt v1.0. Nếu bạn gặp bug hoặc có feedback, mở issue tại [GitHub](https://github.com/xShiroeNguyenx/anime-companion-vscode/issues) — rất welcome!

**Phiên bản hiện tại:** v0.6.4

> 🆕 **Có gì mới ở v0.6.4**:
> - **🐱 Diện mạo mới** — icon extension mới (cô bé tóc hồng tai mèo, đeo tai nghe, cầm laptop tím) cùng ảnh nhân vật toàn thân đồng bộ, hiện ở những chỗ không có model Live2D: ảnh dự phòng, ảnh đại diện trong chat khi chưa chụp chibi, và hình mặc định của cursor chibi.
>
> 🆕 **Mới ở v0.6.3**:
> - **🙆 Hết bị nghiêng đầu mãi** — để yên một lúc, vài model bị nghiêng đầu sang một bên rồi kẹt luôn. Góc nghiêng đầu và độ ngả người khi kéo bị cộng dồn từng khung hình trên những model mà motion idle không điều khiển góc đầu; giờ chúng chỉ có hiệu lực từng khung hình một. Bản sửa này cũng làm biểu cảm Add / Multiply của model không còn "đậm dần" nữa.
> - **🎨 Bảng cài đặt đổi màu theo theme** — khi dùng một theme đi kèm, bảng cài đặt cũng lấy màu nhấn của theme đó.
>
> 🆕 **Mới ở v0.6.2**:
> - **🎨 Theme cho cả VS Code** — 10 theme đi kèm extension: mỗi nhân vật một theme (Hiyori Sakura, Haru Sky, Mao Shrine, Miara Magic) và 6 theme lovely (Strawberry Milk, Peach Latte, Lavender Milk, Matcha Mochi bản sáng; Cotton Candy, Midnight Bunny bản tối). Chuột phải vào em → 🎨 Theme mở 2 cột hai bên để chọn, mỗi dòng có hình xem trước nhỏ; cũng có trong bảng cài đặt và lệnh **Anime Companion: Change Theme…**. Theme cũ của bạn được ghi nhớ để quay lại bất cứ lúc nào.
> - **💬 Em để ý đó nha** — chọn màu của em là em vui, chọn màu nhân vật khác là em hơi ghen, mỗi theme lovely có câu riêng. Bong bóng thoại, menu và 2 cột cũng đổi màu theo theme.
> - **✨ Tuỳ chọn thêm** — `animeCompanion.theme.followCharacter` đổi nhân vật là đổi luôn theme; `animeCompanion.theme.accentColors` nhuộm status bar, tab và nút theo màu nhân vật trên nền theme nào cũng được, không đụng tới màu bạn tự đặt.
> - **🧹 Gọn hơn** — nút Cài đặt nằm dưới cùng menu tròn, Command Palette chỉ còn 12 lệnh Anime Companion thay vì 39 (phần còn lại vẫn có trong menu của em và bảng cài đặt).
> - **⏸️ Tạm tắt đi lang thang** — em tạm không đi vào khung code nữa vì lúc được lúc không và còn giật; sẽ mở lại khi làm xong.
>
> 🆕 **Mới ở v0.6.1**:
> - **🚶 Mở nhiều cửa sổ VS Code thì hiện đúng nhân vật** — mở 2–3 cửa sổ mỗi cửa sổ một model khác nhau thì nhân vật đứng trong khung code có thể **bị nhầm sang model khác**: phần wander đọc model từ settings, trong khi cửa sổ có mở thư mục lại được chọn model riêng cho workspace đó. Đã sửa; ảnh cache lưu trước bản này sẽ được chụp lại một lần.
> - **💾 Cache ảnh không còn phình vô hạn** — trước đây cứ đổi thử một model là để lại một bộ ảnh trên đĩa (~1 MB/model) và **giữ mãi**, đổi thử 100 model là ~96 MB rác. Giờ chỉ giữ **3 model** dùng gần nhất, model đang dùng thì không bao giờ bị xoá.
> - **🚶 Em đi lang thang, mượt hơn** — lúc rời panel em nhỏ dần xuống rồi mới biến mất, thay vì chỉ mờ đi, nên nhìn là biết em đi đâu. Còn lúc đứng trong khung code thì em hết giật: mọi khung hình giờ cắt theo **một khung chung**, và chuyển giữa các dáng là **mờ chồng** chứ không cắt cứng nữa. Ảnh cache từ v0.6.0 sẽ được chụp lại một lần khi bạn cập nhật.
>
> 🆕 **Mới ở v0.6.0**:
> - **🚶 Em đi lang thang qua khung code** — để yên vài phút là em mờ dần khỏi panel rồi hiện ra đứng ở góc trái bên dưới khung code khoảng mười giây, xong tự về. Bạn gõ phím hay di chuột là em về ngay; bạn cuộn code thì em vẫn đứng yên ở góc. Tắt bằng `animeCompanion.wander.enabled`: false.
>
> 🆕 **Mới ở v0.5.9**:
> - **🌱 Em tự làm việc của em** — giữa những lần bạn tương tác, mỗi 40–90 giây em sẽ ngáp, vươn vai, ngó quanh, nghiêng đầu tò mò hoặc lén nhìn bạn rồi quay đi, thay vì lặp mãi một motion idle. Sau 22 giờ thì hay ngáp và dụi mắt hơn; đang mở panel hay chat thì em im. Chạm vào em là lùi lần kế tiếp lại. Tắt bằng `animeCompanion.idleLife.enabled: false`.
> - **🫳 Kéo em ra, thả là em bật về** — kéo thì nhân vật bị kéo lệch theo con trỏ, người nghiêng theo đà nên tóc và váy bay trễ lại. **Giữ nguyên chuột thì em đứng yên ngay chỗ bạn đang giữ**, không tự trôi về; thả chuột ra em mới bật về chỗ cũ kèm vài nhịp lắc. Muốn giữ kiểu cũ là kéo cả khung companion đi? Đặt `animeCompanion.dragMode: "panel"`. Dùng chính hệ vật lý của model. Tắt bằng `animeCompanion.dragMomentum.enabled: false`.
>
> 🆕 **Mới ở v0.5.8**:
> - **👉 Gợi ý cho thao tác nhấn giữ** — để companion yên khoảng một phút, một pill nhỏ kèm mũi tên sẽ chỉ vào thân ("giữ nhẹ chỗ này để em thay đồ") hoặc vào đầu ("giữ nhẹ chỗ này để em đổi biểu cảm & động tác"). Bấm vào pill là mở luôn bảng đó. Gợi ý tạm nghỉ trong phiên khi bạn đã dùng thao tác đó; `animeCompanion.hints.enabled: false` để tắt hẳn.
> - **🖐️ Rê chuột tới đâu, nhân vật đáp lại tới đó** — dừng con trỏ trên một bộ phận là bộ phận đó phản ứng: ngại ngùng ở đầu, giận dỗi ở ngực hay váy, vẫy tay khi chạm tay. Có nhãn nhỏ ghi lời em nói về chỗ đó ("Anh giữ chỗ này xíu đi, em thay đồ cho anh xem nha~"), vùng đó được viền sáng một lát, và con trỏ đổi theo từng vùng — cây lược trên tóc, chiếc váy ở thân, trái tim gạch chéo hay chiếc nơ gạch chéo ở chỗ em không cho đụng, bàn tay mở ở tay em — tất cả cùng bộ mũi tên hồng với con trỏ trái tim. Phải **dừng** chuột mới tính, mỗi vùng nghỉ vài giây sau khi phản ứng; tắt bằng `animeCompanion.hoverReactions.enabled: false`.
> - **🤭 Cù lét, vuốt tóc, nắm tay** — rê chuột qua lại ở eo là em cười (mở thành tựu bí mật); vuốt chậm nhiều lần trên đầu là vuốt tóc, tính vào chuỗi thành tựu **Vuốt tóc** mới (25 / 100 / 500 lần); dừng ở tay rồi nhích nhẹ là nắm tay. Nhãn tên vùng giờ nằm **bên cạnh** nhân vật nên đọc rõ trên mọi bộ đồ.
> - **🏆 Thành tựu hiện hai cột hai bên** — Thành tựu mở cùng kiểu hai cột như Trang phục / Biểu cảm / Motion: thành tựu và thành tựu bí mật bên trái, nhiệm vụ và ký ức bên phải, nhân vật vẫn thấy trọn ở giữa. Bấm ☆ Khoe là đổi tại chỗ; bảng giữ nguyên tới khi bấm **×**.
>
> 🆕 **Mới ở v0.5.7**:
> - **⚙️ Cài đặt theo kiểu companion** — chuột phải › **Cài đặt** (hoặc lệnh `Anime Companion: Open Settings`) giờ mở trang cài đặt riêng cùng tông: mọi tuỳ chọn gom thành Model, Âm thanh, Lời nhắn, Pomodoro, Chibi Cursor, Chat AI, Desktop; có ô tìm, công tắc / thanh kéo / nút chọn đúng kiểu, nút ↺ về mặc định cho từng mục, và nút mở nhanh bảng Ảnh nền, Settings UI của VS Code, settings.json.
> - **🎡 Menu chuột phải hình tròn** — chuột phải là menu bung thành vòng tròn quanh con trỏ: icon trên vòng, tên mục hiện ở tâm khi rê; bấm một danh mục thì vòng đổi thành các mục con, ↩ ở tâm để quay lại. Chuột phải lần nữa, click ra ngoài hoặc Esc để đóng. Thích menu dọc cũ? `animeCompanion.menuStyle: "list"`.
> - **Hai cột hai bên, tinh chỉnh** — **Đổi Model** cũng hiện hai cột như Trang phục / Biểu cảm / Motion; nút **×** dời xuống đáy cột phải và đứng yên khi danh sách cuộn; tiêu đề hiện đủ chữ. Bấm một motion thì hàng đó sáng lên và nhấp nháy, biết ngay là đã bấm trúng.
> - **Biết model có gì** — đổi model xong hiện một bubble cho biết model có bao nhiêu bộ đồ, biểu cảm, motion; header panel giờ ghi **Anime Companion: <tên model>**.
>
> 🆕 **Mới ở v0.5.6**:
> - **↔️ Hai cột hai bên thay cho popup** — Trang phục, Biểu cảm và Motion giờ mở thành hai cột mảnh ở hai bên nhân vật, nên chọn tới đâu thấy model đổi tới đó. Cột mở sẵn để so qua lại; đóng bằng **×** hoặc Esc.
>
> 🆕 **Mới ở v0.5.5**:
> - **👗 Trang phục lấy thẳng từ file của model** — companion đọc mọi file `.exp3.json` mà model Live2D khai báo; file nào đổi quần áo (không phải đổi mặt) sẽ được liệt kê ở **chuột phải › Diện mạo › Trang phục**. Chọn một bộ là mặc luôn cho tới khi đổi; **Mặc định** trả về diện mạo gốc của model. Không cần cấu hình gì.
> - **😊 Biểu cảm của model** — những khuôn mặt mà tác giả đã vẽ sẵn cho nhân vật hiện ở **Diện mạo › Biểu cảm**, bấm một cái là xem ngay. Setting mới `animeCompanion.expressionMap` cho phép *mood* của companion (vui, ngại, giận…) dùng chính các khuôn mặt vẽ sẵn đó thay cho bộ preset tham số có sẵn.
> - **🎬 Motion của mọi model** — danh sách motion group giờ đọc thẳng từ model, nên model có group không tên `Idle` / `TapBody` / `TapHead` (ví dụ `待机`, `摸头`, `打哈欠`) cuối cùng cũng cử động được: idle của chính model tự lặp, xoa đầu/chọc map sang group tương ứng, và **Diện mạo › Motion** liệt kê đủ mọi group theo tên thật.
> - **☝️ Nhấn giữ** — giữ model qua mốc xoa đầu: giữ ở **thân** mở popup **Trang phục**, giữ ở **đầu** mở bảng **Biểu cảm & Motion** của riêng model. Không cần chuột phải.
>
> Kế thừa từ **v0.5.4** (🔄 Alt + kéo để xoay, 👀 tự nhìn theo con trỏ), **v0.5.3** (🔗 ảnh nền từ URL), **v0.5.1** (🌸 Trình sửa Markdown WYSIWYG), **v0.5.0** (🖼️ bảng điều khiển Ảnh nền) và **v0.4.0** (Agent Accounts, 💬 Pet Quick Chat).

![Anime Companion hero](images/01-hero-companion-panel.png)

## 📦 Cài đặt

### VS Code (Microsoft Marketplace)
```bash
code --install-extension shiroenguyen.anime-companion-vscode
```

### Cursor / VSCodium / Theia / Gitpod (Open VSX Registry)
```bash
code --install-extension shiroenguyen.anime-companion-vscode
```
Hoặc tải `.vsix` từ [Open VSX page](https://open-vsx.org/extension/shiroenguyen/anime-companion-vscode) → `code --install-extension <file>`.

### Manual install (mọi VS Code-based editor)
1. Tải `.vsix` mới nhất từ [GitHub Releases](https://github.com/xShiroeNguyenx/anime-companion-vscode/releases).
2. Trong editor: `Ctrl+Shift+P` → **Extensions: Install from VSIX...** → chọn file vừa tải.

---

## ✨ Tính năng nổi bật

### 🌸 Trình sửa Markdown (WYSIWYG) — trong cửa sổ riêng

- **Sửa file `.md` trực quan như rich-text editor** (kiểu CKEditor) — không chia đôi preview, không phải vật lộn với cú pháp thô. Bấm nút **🌸 bông hoa** trên thanh tiêu đề editor (hoặc item **🌸** nhấp nháy ở status bar) để mở file Markdown đang xem trong một **tab full-size riêng** (không split).
- **Ghi thẳng vào file** khi Save (`Ctrl/Cmd+S` cũng được), đồng bộ với tab editor thường. **An toàn theo thiết kế:** chỉ ghi khi bạn thực sự sửa, nên chỉ xem thì không đụng tới file — kèm cảnh báo một lần rằng khi lưu sẽ chuẩn hoá lại định dạng Markdown.
- **🌗 Dark / Light** toggle ở header, nhớ lựa chọn cho mọi file và cửa sổ.
- **Phong cách Anime Companion** — header hồng sakura với 🌸 lắc lư, nút Save dạng viên kẹo, toolbar đồng bộ tông, font dễ thương.

**Bắt đầu nhanh:** mở file `.md` bất kỳ → bấm nút **🌸** (góc trên-phải editor) hoặc chạy `Open in Anime Markdown Editor` từ Command Palette.

> ⚠️ Sửa qua editor WYSIWYG sẽ chuẩn hoá lại định dạng Markdown khi lưu (list marker, nhấn mạnh, spacing, HTML thô). Đó chính là lý do editor không bao giờ ghi nếu bạn chưa thực sự thay đổi gì.

### 🖼️ Ảnh nền (workbench) — kèm bảng điều khiển thật sự

![Bảng điều khiển ảnh nền](images/13-background-image.png)

- **Đặt ảnh của bạn phía sau VS Code** — editor, sidebar, panel — hoặc một ảnh **Toàn cửa sổ** phủ cả màn hình. Giống extension "Background" nổi tiếng (vá file workbench của VS Code vì không có API công khai), nhưng điểm nhấn ở đây là **bảng điều khiển trực quan** thay vì sửa JSON rối rắm.
- **Theo từng vùng hoặc toàn cửa sổ:**
  - 🪟 **Toàn cửa sổ** — một ảnh phủ cả cửa sổ (editor + sidebar + panel + activity/status bar).
  - 📝 **Editor / 📁 Sidebar / 🖥️ Panel** — ảnh riêng *nằm sau chữ* của từng vùng, bật/tắt độc lập.
- **Điều khiển thân thiện** cho mỗi vùng: chọn ảnh kèm thumbnail, **độ mờ** / **làm mờ** / **kích thước** (phủ kín / vừa khung / lặp / kéo giãn) / **vị trí** (lưới 3×3), và **xem trước trực tiếp** ngay trong panel.
- **Lifecycle minh bạch** — những điểm "đau" mà các extension chỉ-JSON hay giấu thì ở đây hiển thị rõ:
  - **Áp dụng (reload cửa sổ)** để thấy thay đổi; **Tắt & Khôi phục** để gỡ sạch.
  - Tự vá lại sau khi VS Code cập nhật; tự dọn dẹp khi gỡ extension (hook `vscode:uninstall`).
  - Toggle tùy chọn **"Tắt cảnh báo installation corrupt"** (vá checksum trong `product.json`).
  - Ghi chú rõ về reload / vá lại sau update / cần Administrator nếu cài ở Program Files.
- **Đa ngôn ngữ** — panel theo ngôn ngữ tin nhắn (vi / en / ja) và đổi ngay khi bạn đổi.

**Bắt đầu nhanh:** Command Palette → `Background Image: Open Control Panel` (hoặc menu chuột phải companion → **Diện mạo › 🖼️ Ảnh nền**) → chọn ảnh → **Áp dụng**.

> ⚠️ Thay đổi ảnh nền cần **reload cửa sổ**, phải **vá lại sau khi VS Code update**, và nếu cài ở Program Files có thể cần chạy VS Code bằng quyền Administrator một lần. Panel giải thích đầy đủ. v1 hỗ trợ **VS Code stable** (chạy được cả trên Cursor).

### 💬 AI Chat Companion

![Chat panel streaming](images/03-chat-panel-streaming.png)

- **Chat trực tiếp với companion** qua panel slide-in cạnh Live2D character. Hỏi về code đang viết, lấy ý tưởng, học framework mới — companion giữ persona anime trong khi trả lời.
- **8 LLM provider** với 1 default no-key:
  - 🟢 **GitHub Copilot (mặc định, không cần API key)** — dùng subscription Copilot có sẵn qua `vscode.lm`. Hỗ trợ mọi model Copilot expose: gpt-4o, claude-3.5/3.7-sonnet, gemini-1.5-pro, o1-mini…
  - 🤖 **Anthropic Claude — BYOK**: claude-opus-4-7, claude-sonnet-4-6, claude-haiku-4-5.
  - 🤖 **OpenAI GPT — BYOK**: gpt-4o, gpt-4o-mini, o1-mini.
  - 🤖 **Google Gemini — BYOK** (free tier khả thi): gemini-2.5-flash/pro/flash-lite, gemini-2.0-flash.
  - 🆕 **xAI Grok — BYOK**: grok-2-latest, grok-3, grok-beta.
  - 🆕 **DeepSeek — BYOK**: deepseek-chat, deepseek-reasoner (ẩn chain-of-thought).
  - 🆕 **OpenRouter — BYOK**: gateway tới 100+ model gồm cả `:free` tier (Claude, GPT, Llama, Gemini, DeepSeek, …) chỉ với 1 key duy nhất.
  - 🆕 **Ollama (local, không key)** — talk với Ollama server local (default `http://localhost:11434`). Fully offline. Pull bất kỳ model nào với `ollama pull llama3.2`.

![Provider picker](images/04-chat-provider-picker.png)

- **BYOK an toàn**: API keys lưu trong VS Code SecretStorage (OS keychain encrypted). Webview không bao giờ thấy key.
- **Streaming token-by-token** với sparkle caret ✨ + thinking dots animation 3 chấm hồng khi đợi response.
- **Multi-conversation**: persist history qua restart, list/rename/delete trong sidebar, active conversation per-workspace.
- **Context awareness**:
  - 📌 Toggle attach editor selection.
  - 📄 Toggle attach toàn bộ active file.
  - `#filename` — autocomplete picker file trong workspace.
  - Right-click code → "Ask Companion About Selection" → stage selection + open chat.

![Context mention](images/05-chat-context-mention.png)

- **Sentiment reactions**: companion thật sự visibly phản ứng — câu trả lời vui → `TapBody` + happy mood; thinking → `TapHead` + idle; lỗi/buồn → sleepy.
- **Copy câu trả lời** 1 click: mỗi assistant bubble đã hoàn thành có nút clipboard nhỏ góc dưới phải (ẩn khi đang stream). Click → swap sang checkmark với pop animation, bubble flash xanh. Copy raw markdown — không dính label "Copy" từ code blocks bên trong reply.
- **Persona**: 4 preset (`cute` / `professional` / `tsundere` / `energetic`) hoặc custom system prompt riêng.
- **Avatar + tên** lấy từ Live2D model đang dùng — assistant bubble hiển thị "Hiyori" hoặc "Miara" thay vì "Companion" generic.

**Quick start:**
1. Mở panel Anime Companion (bottom panel hoặc `Ctrl+Shift+P` → `Anime Companion: Show`).
2. Click nút 💬 góc dưới phải để mở chat panel.
3. Mặc định provider là **GitHub Copilot** — chỉ cần đã sign in Copilot trong VS Code là gõ câu hỏi và Send.
4. Muốn dùng BYOK hoặc Ollama? Click ⚙ → đổi provider → click 🔑 → paste key (hoặc set endpoint cho Ollama).

### 🎭 Live2D Companion

![Live2D models](images/02-live2d-models-gallery.png)

- **4 model Live2D Sample** dùng Free Material License: **Hiyori**, **Haru**, **Mao**, **Miara**. Hiyori bundled trong `.vsix`, 3 model còn lại lazy download lần đầu chọn.
- Render bằng `pixi-live2d-display` + Cubism Core qua local HTTP server (bypass CSP của VS Code).
- **Live panel resize**: kéo panel VS Code cao/thấp/rộng thì character tự refit realtime. Works cả ở default flex layout lẫn sau khi đã drag companion sang chỗ khác — không bao giờ cắt chân nhờ bottom breathing margin nhỏ cho animation sway.
- Có fallback ảnh tĩnh nếu Live2D load lỗi.
- Expression blending mượt qua PIXI ticker — chuyển trạng thái cảm xúc không bị giật.
- **Tương tác trực tiếp**: **Alt + kéo chuột trái** quay đầu/thân về phía con trỏ (giới hạn ~±30° — Live2D là 2.5D, không xoay 360° thật), và nút **Dõi chuột** (chuột phải → **Diện mạo**) cho mắt tự dõi theo chuột. Rê chuột qua lại quá nhanh là companion chóng mặt, xin bạn chậm lại. Click/double-click vẫn là chọc, giữ lâu vẫn là xoa đầu.
- **Trang phục & biểu cảm từ chính model**: mọi file `.exp3.json` model khai báo được đọc ngay khi load và phân loại theo tham số nó điều khiển — file đổi quần áo vào **Diện mạo › Trang phục**, khuôn mặt vẽ sẵn vào **Diện mạo › Biểu cảm**. Trang phục giữ nguyên cho tới khi đổi; biểu cảm có thể xem trực tiếp hoặc nối vào mood của companion qua `animeCompanion.expressionMap` (xem mục [Trang phục & Biểu cảm](#-trang-phục---biểu-cảm-từ-model-của-bạn)).
- **Motion nhận diện theo từng model**: vòng idle và phản ứng chọc / xoa đầu tự tìm đúng motion group thật của model dù tên là gì (`Idle` hay `待机`, `TapHead` hay `摸头`…), và **Diện mạo › Motion** liệt kê đủ theo tên. Group có tên gợi nội dung gắn với "độ thiện cảm" chỉ chạy khi bạn tự chọn trong popup, không bao giờ bị phản ứng tự kích.
- Có thể thêm model local do chính user tự tải về qua setting `animeCompanion.customModelRoots` hoặc `animeCompanion.customModels` (xem [MODEL_LICENSE_AUDIT.md](../MODEL_LICENSE_AUDIT.md)).
- Nếu đang mở workspace, model được lưu theo từng workspace; có command reset về global model.

### 🐥 Cursor Chibi

![Cursor chibi](images/07-cursor-chibi.png)

- Có thể bật **chibi sprite bám theo con trỏ editor** bằng `Anime Companion: Toggle Cursor Chibi` hoặc setting `animeCompanion.cursorChase.enabled`.
- Có command `Anime Companion: Tune Cursor Chibi Position` để chỉnh live theo `Up/Down/Left/Right`, tăng giảm size, rồi lưu vào settings global.
- Có thể **capture chibi trực tiếp từ model Live2D đang render** bằng `Anime Companion: Capture Chibi from Model`; extension sẽ auto-crop nền trong suốt, scale gọn, rồi dùng ngay làm sprite cho model hiện tại.
- Có command `Anime Companion: Reset Captured Chibi` để xoá PNG đã capture và fallback về icon bundled.
- Chibi chỉ bám theo editor thật (`file`, `untitled`, `vscode-userdata`) để tránh leak sang Output / Debug Console.

### 🪪 Agent Accounts (swap tài khoản Claude / Codex)

- **Lưu nhiều tài khoản agent-CLI rồi đổi qua lại mà không cần đăng nhập lại.** Companion snapshot file credential của từng CLI rồi restore atomically khi switch — y tinh thần PowerShell script tự viết để đổi tài khoản, nhưng được port sang Node `fs` cross-platform và gắn thẳng vào right-click menu của pet.
- **Backend registry tool-agnostic** — thêm CLI mới chỉ cần 1 file backend (interface `AccountBackend`) + 1 dòng `registerBackend(...)`. Toàn bộ UI (popup, panel, status bar, command palette) tự discover qua registry.
- **Backend đã ship:**
  - 🤖 **Claude Code** — snapshot `~/.claude/.credentials.json` + settings; identity hiển thị dạng `sub=team · org=09eb97ad · exp=…` để dễ phân biệt tài khoản.
  - ⚡ **Codex** — snapshot `~/.codex/auth.json`; identity hiển thị `mode=chatgpt · email · plan=plus` (decode từ payload JWT id_token, không in token).
- **Per-tool active detection** — không tin vào lần switch cuối, extension đọc credential live của từng backend rồi match signature với snapshot. Vậy nên swap bằng tool ngoài (PowerShell script) cũng được phản ánh đúng. Nhiều tool có thể "active" đồng thời — Claude tài khoản A *cùng lúc* Codex tài khoản B.
- **Popup ngay tại pet** — right-click pet → **Agent ›**:
  - **🔁 Đổi nhanh** — list profile group theo tool, click row để swap.
  - **💾 Lưu hồ sơ hiện tại** — inline tool picker (auto chọn khi 1, buttons khi ≥2) + input tên — tất cả bám theo pet, không nhảy lên VS Code QuickPick.
  - **👀 Quản lý hồ sơ…** — webview panel đầy đủ với Use / Rename / Delete + section theo tool.
- **Status bar item** — hiển thị profile đang active (hoặc "N accounts" + tooltip khi nhiều tool). Click → Quick Switch.
- **Restore an toàn** — mỗi file ghi qua `<final>.tmp` rồi `fs.rename`. Rolling 3 backup per tool trước mỗi restore. Snapshot rỗng/thiếu → từ chối, không clobber credential live.
- **Nhắc restart CLI** — sau mỗi swap, info toast nhắc restart `claude` / `codex` để load token mới. Extension không tự kill process.

**Quick start:**
1. Đăng nhập `claude` (hoặc `codex`) trong terminal để có file credential.
2. Right-click pet → **Agent → 💾 Lưu tài khoản hiện tại…** → đặt tên (vd `work`).
3. Logout, login tài khoản thứ 2, lặp lại với tên khác (vd `personal`).
4. Right-click pet → **Agent → 🔁 Đổi nhanh** → chọn → credential được swap. Restart CLI để dùng tài khoản mới.

### 🪟 Desktop Companion (Windows v1)

![Desktop pet](images/06-desktop-pet-window.png)

- Có thể chạy companion thành **cửa sổ desktop nổi riêng** thay vì chỉ nằm trong panel của VS Code.
- Bật bằng setting `animeCompanion.desktopCompanion.enabled`, sau đó reload window để áp dụng.
- Khi Desktop Companion bật, panel trong VS Code sẽ tự ẩn để tránh chạy 2 instance Live2D cùng lúc.
- Binary desktop pet được **lazy download** từ GitHub Releases ở lần bật đầu tiên; có thể override bằng `animeCompanion.desktopCompanion.devBinaryPath` khi test local.
- Hỗ trợ các tùy chọn `alwaysOnTop`, `clickThrough`, `size`, `position`, `opacity`.
- v1 hiện **Windows-only**. Mac/Linux chưa ship binary chính thức ở bản này.

### 💫 Tương tác đa dạng

- **Single Click** — chạm nhẹ (Surprised).
- **Double / Triple Click** — vui vẻ (Happy).
- **Long Press > 0.8s** — Headpat → Shy → Love kèm hiệu ứng trái tim.
- **Giữ tiếp ≈ 1,6 s** — hai cột mảnh hiện ở hai bên nhân vật: giữ ở **thân** ra danh sách **Trang phục**, giữ ở **đầu** ra **Biểu cảm** (trái) và **Motion** (phải) của riêng model. Cột mở sẵn để thử qua lại, đóng bằng **×** hoặc Esc. Cú nhả tay không bao giờ chọn nhầm mục.
- **Spam Click** — companion sẽ cáu (Angry) "Đừng bấm nữa!".

### 🔊 Audio + Lip-sync 3 ngôn ngữ

- **Japanese (ja)** — VoiceVox Shikoku Metan, giọng anime Nhật.
- **Tiếng Việt (vi)** — bundled lines + extended voice assets lazy-download khi cần.
- **English (en)** — bundled lines + extended voice assets lazy-download khi cần.
- Bubble message và voice tách riêng: có thể để voice `ja` nhưng text `vi` / `en` / `ja`.
- Tự động nhép môi qua `model.speak()`, fallback HTML5 Audio nếu PIXI Audio plugin gặp sự cố.
- Có thể tắt extended voice assets bằng `animeCompanion.voiceAssets.enableExtended` nếu muốn chỉ dùng audio bundled.

### 🎧 Background Ambient

![Ambient menu](images/10-ambient-menu.png)

- Có sẵn **3 preset ambient**: **Lofi**, **Rain**, **Cafe** để bật nhạc nền/không khí làm việc ngay trong companion.
- Ambient phát loop riêng với voice của companion, nên vẫn nghe được reaction voice + nhạc nền cùng lúc.
- Có thể tắt hẳn bằng preset `off` hoặc chỉnh volume bằng `animeCompanion.ambientVolume`.
- Hỗ trợ thêm **custom local ambient tracks** qua setting `animeCompanion.customAmbientTracks`.

### 🤖 Reactive Engine — phản ứng theo môi trường code

| Sự kiện | Phản ứng |
|---|---|
| Lỗi tăng / giảm trong Problems panel | Bubble than vãn / khen ngợi |
| Save spam (Ctrl+S liên tục) | "Ctrl+S warrior detected! 🛡️" |
| Typing nhanh | "Speed coding mode activated! 💨" |
| Gõ `TODO` / `FIXME` / `console.log` | Easter egg riêng cho từng keyword |
| Từ khoá custom do user định nghĩa | Bubble riêng theo `animeCompanion.customKeywords` |
| Build success / fail | "Build OK! 🎉" / "Toang rồi 😭" |
| Debug start / stop | "Detective mode: ON 🕵️" |
| Đổi git branch | "Đổi branch rồi à? 🌿" |
| Commit mới | "Nice commit! 💪" |
| Merge conflict | "Merge conflict kìa! 😨" |
| Nhiều file uncommitted | "{count} files thay đổi rồi, commit sớm nha!" |
| Code 30 phút liên tục | Nhắc nghỉ ngơi, uống nước |
| Ít hoạt động / nhiều lỗi / vừa code sung | Đổi mood `sleepy` / `angry` / `happy` |

Mỗi kênh đều có thể bật/tắt độc lập qua settings.

### 🏆 Achievements

![Achievements](images/09-achievements-panel.png)

- Có sẵn **23 thành tựu**: 6 chain tiến hóa cho `save`, `fix bug`, `commit`, `thời gian code`, `AI chat`, `Pomodoro`, cộng thêm 4 secret achievements.
- Panel achievements giờ hiển thị dạng **evolution tree** ngay trên companion, có rarity (`Common` → `Mythic`), hiệu ứng unlock theo độ hiếm, lane riêng cho từng chain và lane bí mật chỉ hé hint trước khi unlock.
- Cùng panel đó giờ có thêm **daily / weekly quest** và khu **companion memory** để nhắc lại các thành tựu, quest và cột mốc mà hai bên đã mở cùng nhau.
- Phần thưởng local-first cũng đã có thật: quest và achievement giờ cấp `gems`, `tickets`, cosmetic và voice pack, hoàn toàn offline-friendly và không cần backend.
- Có command xem achievements ngay trong VS Code, kèm fallback Quick Pick nếu panel không mở.

### 📊 Stats
- Theo dõi số lần `save`, `commit`, số lỗi đã fix, thời gian code hôm nay, tổng thời gian code all-time, số lần hỏi AI, tiến độ Pomodoro, quest đang chạy và các memory gần đây.
- Có thêm **profile local** gồm level, affinity, top achievement, inventory unlock và export **share card PNG**.
- Có command mở quick view stats ngay trong VS Code.

### 🍅 Pomodoro tích hợp

![Pomodoro running](images/08-pomodoro-running.png)

- Vòng work/break tự động (mặc định 25/5 phút, tuỳ chỉnh được).
- Status bar hiển thị countdown `🔥 23:42` lúc đang focus, `☕ 04:12` lúc break.
- Có overlay ring ngay trên companion.
- Click status bar để stop nhanh.

### 🖱️ Custom Right-click Menu

![Right-click menu](images/11-rightclick-menu.png)

Click chuột phải lên companion là menu **bung thành vòng tròn** quanh con trỏ: icon trên vòng, tên mục hiện ở tâm khi rê; bấm danh mục thì vòng đổi thành mục con, ↩ ở tâm để quay lại. Đặt `animeCompanion.menuStyle` = `list` nếu muốn menu dọc cũ. Kiểu nào cũng không cần Command Palette:

- 🚀 **Run** — restart hoặc start debug session
- 🔧 **Git** — `Commit`, `Pull`, `Push`
- 💬 **Chat AI** — `Quick Chat`; ở panel mode có thêm `Open Chat`, `New Conversation`, `Ask About Selection`, `Configure Provider`, `Clear All`
- 🌸 **Diện mạo** — `Đổi Model`, `Trang phục`, `Biểu cảm`, `Chụp Chibi`, `Chibi Cursor`, `Chỉnh Chibi`, `Dõi chuột`, `Ảnh nền`, `Reset vị trí`, `Motion`, `Chọc nhẹ`
- 🔊 **Âm thanh** — `Voice`, `Messages`, `Ambient`, `Mute` / `Unmute`
- 🍅 **Quy trình** — `Start Pomodoro`, `Stop Pomodoro`, `Stats`, `Achievements`, `Quests`, `Profile`, `Share Card`
- 🪪 **Agent** — `Quản lý tài khoản…`, `Đổi nhanh…`, `Lưu tài khoản hiện tại…`, `Tài khoản GitHub…` (swap tài khoản Claude · Codex · GitHub; popup gắn ngay tại pet)
- 🖥️ **Desktop Companion** — `Switch to Desktop` / `Switch to Panel`, thêm `Toggle Click-Through` khi đang ở desktop mode, và `Reset Workspace Model`
- ⚙️ **All Settings** — mở Settings UI đã filter sẵn

### 🌙 Quiet Hours
Đặt khung giờ tắt mọi bubble, ví dụ trong giờ họp:

```json
"animeCompanion.quietHours": ["09:00-12:00", "22:00-06:00"]
```

Mood/expression vẫn cập nhật bình thường — chỉ tắt message để không phân tâm.

### 🪄 Custom Phrases & Keywords
Bạn có thể thêm câu riêng cho companion:

```json
"animeCompanion.customPhrases.idle": ["Nhớ uống nước nha~"],
"animeCompanion.customPhrases.save": ["Save đẹp lắm đó!"],
"animeCompanion.customPhrases.error": ["Bình tĩnh, mình sửa được mà."]
```

Hoặc thêm keyword reaction riêng:

```json
"animeCompanion.customKeywords": {
  "refactor": ["Refactor gọn gàng nha~"],
  "NOTE": ["Có note mới rồi đó!"]
}
```

### 🎵 Custom Ambient Tracks
Bạn có thể thêm track local của riêng mình để hiện trong Ambient panel:

```json
"animeCompanion.customAmbientTracks": [
  {
    "label": "My Lofi",
    "path": "D:/Music/lofi.mp3",
    "description": "Personal focus mix"
  }
]
```

Sau đó mở menu chuột phải → **Ambient** để chọn track. Volume dùng chung setting:

```json
"animeCompanion.ambientVolume": 30
```

### 📁 Custom Local Models
Nếu bạn có một thư mục gốc như `D:/model` và bên trong là nhiều thư mục con model local, chỉ cần trỏ một lần:

```json
"animeCompanion.customModelRoots": [
  "D:/model"
]
```

Extension sẽ tự quét từng thư mục con trực tiếp. Thư mục nào có file `.model3.json` sẽ tự xuất hiện trong model picker.

Nếu muốn chỉnh riêng tên hiển thị, mô tả, hoặc chỉ định file `.model3.json` cụ thể, bạn vẫn có thể override bằng:

```json
"animeCompanion.customModels": {
  "my-model": {
    "name": "My Model",
    "path": "D:/model/MyModel",
    "modelFile": "MyModel.model3.json",
    "description": "Custom local model"
  }
}
```

### 👗 Trang phục & 😊 Biểu cảm từ model của bạn

Nếu `model3.json` của model có khai báo file biểu cảm (`FileReferences.Expressions`), companion sẽ tải hết ngay sau khi model hiện ra và tự phân loại theo tham số mỗi file điều khiển:

- File chủ yếu điều khiển tham số khuôn mặt (`ParamEye*`, `ParamBrow*`, `ParamMouth*`, `ParamCheek*`, …) hiện ở **chuột phải › Diện mạo › Biểu cảm**. Chọn để xem khuôn mặt đó; **Mặc định** trả quyền lại cho hệ thống mood.
- Phần còn lại — các công tắc quần áo với tham số do tác giả tự đặt tên như `ParamC1`, `ParamSkirtTr` — hiện ở **Diện mạo › Trang phục**. Trang phục giữ nguyên cho tới khi bạn đổi; đổi biểu cảm hay mood không bao giờ làm model "cởi đồ". **Mặc định** trả về đúng những gì `.moc3` quy định.

Không có file trang phục? Nếu model giữ bộ đồ dưới dạng **tham số** — mỗi bộ một công tắc như `ParamC0` 常服, `ParamC1` 睡衣, `ParamC2` 毛衣, rất phổ biến ở model xuất từ game — chúng vẫn được đưa lên popup tự động (đọc từ `cdi3.json` của model), tên quen thuộc được dịch sẵn (Đồ ngủ, Đồ len, …) và tên gốc của tác giả hiện ở tooltip. Các công tắc chỉ khác nhau số đuôi được coi là một tủ đồ, chọn bộ này thì các bộ kia tắt. **Mặc định** trả lại đúng diện mạo gốc của moc.

Model không có cả file biểu cảm lẫn công tắc trang phục (ví dụ Hiyori) sẽ thấy một dòng giải thích ngắn trong popup thay vì danh sách trống.

Để **mood** của companion dùng chính khuôn mặt vẽ sẵn của model thay cho preset có sẵn, map theo tên. Model thường đặt tên `exp_01`, `exp_02`… nên hãy xem trước từng mục trong popup Biểu cảm. Một map dùng chung cho mọi model:

```json
"animeCompanion.expressionMap": {
  "happy": "exp_02",
  "shy": "exp_03",
  "angry": "exp_05"
}
```

Hoặc map riêng theo id model (mục riêng của model sẽ thay thế hoàn toàn map chung đối với model đó):

```json
"animeCompanion.expressionMap": {
  "mao": { "happy": "exp_02", "surprised": "exp_06" },
  "my-model": { "happy": "smile" }
}
```

Các mood: `neutral`, `happy`, `shy`, `angry`, `surprised`, `sleepy`, `love`, `focus`. Chỉ mục được phân loại là khuôn mặt mới được nhận (không thể map trang phục vào mood); mood không map vẫn dùng preset có sẵn.

---

## ⚙️ Cấu hình

![Settings UI](images/12-settings-ui.png)

Chuột phải lên companion → **Cài đặt** (hoặc chạy `Anime Companion: Open Settings`) để mở trang cài đặt riêng của companion, gom nhóm và tìm được. Muốn xem bản gốc thì bấm nút ở header trang đó, hoặc mở Settings (`Ctrl+,`) và tìm `Anime Companion`.

| Setting | Default | Mô tả |
|---|---|---|
| `animeCompanion.model` | `hiyori` | Chọn model hiện tại. |
| `animeCompanion.customModelRoots` | `[]` | Danh sách thư mục gốc để tự quét model local. |
| `animeCompanion.customModels` | `{}` | Khai báo thêm model local do user tự tải về. |
| `animeCompanion.expressionMap` | `{}` | Map mood (`happy`, `shy`, `angry`, …) sang tên biểu cảm model khai báo — một map chung, hoặc theo id model. Mood không map vẫn dùng preset có sẵn. |
| `animeCompanion.modelDownloadBaseUrl` | GitHub Releases URL | Base URL để lazy-download model zip. |
| `animeCompanion.voiceLanguage` | `ja` | `ja` / `vi` / `en` cho audio. |
| `animeCompanion.messageLanguage` | `vi` | `vi` / `en` / `ja` cho bubble text. |
| `animeCompanion.muted` | `false` | Tắt toàn bộ audio. |
| `animeCompanion.ambientPreset` | `off` | Ambient hiện tại: `off` / `lofi` / `rain` / `cafe` hoặc track custom. |
| `animeCompanion.ambientVolume` | `30` | Âm lượng ambient từ `0` đến `100`. |
| `animeCompanion.customAmbientTracks` | `[]` | Danh sách track ambient local tự thêm. |
| `animeCompanion.characterSize` | `medium` | `small` / `medium` / `large`. |
| `animeCompanion.hints.enabled` | `true` | Hiện gợi ý khi để yên lâu, chỉ vào chỗ cần nhấn giữ (thân → Trang phục, đầu → Biểu cảm & Motion). |
| `animeCompanion.hoverReactions.enabled` | `true` | Phản ứng khi dừng chuột trên một bộ phận: biểu cảm, nhãn tên vùng, viền sáng và con trỏ riêng. |
| `animeCompanion.idleLife.enabled` | `true` | Cử chỉ tự phát giữa các lần tương tác (ngáp, vươn vai, ngó quanh), tuỳ giờ và tâm trạng. |
| `animeCompanion.theme.followCharacter` | `false` | Đổi nhân vật thì VS Code đổi luôn sang theme của nhân vật đó. Chọn theme bằng tay qua **Anime Companion: Change Theme…** hoặc mục 🎨 Theme trong bảng cài đặt. |
| `animeCompanion.theme.accentColors` | `false` | Nhuộm status bar, tab đang mở, badge, nút và con trỏ theo màu nhân vật, trên nền theme nào cũng được. Không bao giờ ghi đè màu bạn tự đặt trong `workbench.colorCustomizations`. |
| `animeCompanion.theme.accentColor` | `""` | Màu nhấn dạng `#RRGGBB`; để trống thì theo nhân vật. |
| `animeCompanion.dragMomentum.enabled` | `true` | Kéo em thì người nghiêng theo đà, tóc và váy bay trễ lại; thả ra thì lắc lư rồi đứng thẳng. |
| `animeCompanion.dragMode` | `character` | Kéo thì cái gì di chuyển: nhân vật (thả là về chỗ cũ) hay cả khung panel (ở lại chỗ mới). |
| `animeCompanion.menuStyle` | `radial` | Kiểu menu chuột phải: `radial` (vòng tròn quanh con trỏ) hoặc `list` (menu dọc cũ). |
| `animeCompanion.showOnStartup` | `true` | Tự hiện panel khi VS Code khởi động. |
| `animeCompanion.messageIntervalMin` / `Max` | `10` / `20` | Khoảng cách giữa các idle bubble (giây). |
| `animeCompanion.pomodoroWorkTime` / `BreakTime` | `25` / `5` | Thời lượng work / break (phút). |
| `animeCompanion.breakReminderMinutes` | `30` | Phút code liên tục trước khi nhắc nghỉ. |
| `animeCompanion.cursorChase.enabled` | `false` | Bật chibi sprite bám theo vị trí con trỏ trong editor. |
| `animeCompanion.cursorChase.size` | `small` | Preset size cho cursor chibi: `small` / `medium` / `large`. |
| `animeCompanion.cursorChase.sizePx` | `0` | Override size pixel chính xác cho cursor chibi. `0` = dùng preset. |
| `animeCompanion.cursorChase.offsetX` / `offsetY` | `0` / `0` | Offset tinh chỉnh vị trí cursor chibi theo pixel. |
| `animeCompanion.reactive.diagnostics` | `true` | Toggle phản ứng theo errors/warnings. |
| `animeCompanion.reactive.save` | `true` | Toggle phản ứng theo save. |
| `animeCompanion.reactive.typing` | `true` | Toggle phản ứng tốc độ gõ + Easter eggs. |
| `animeCompanion.reactive.git` | `true` | Toggle Git polling. |
| `animeCompanion.quietHours` | `[]` | Khung giờ tắt message. |
| `animeCompanion.customPhrases.idle` | `[]` | Thêm câu cho idle bubble. |
| `animeCompanion.customPhrases.save` | `[]` | Thêm câu cho save reaction. |
| `animeCompanion.customPhrases.error` | `[]` | Thêm câu cho error reaction. |
| `animeCompanion.customKeywords` | `{}` | Map keyword → list message custom. |
| `animeCompanion.desktopCompanion.enabled` | `false` | Bật companion dạng cửa sổ desktop nổi thay cho panel VS Code. |
| `animeCompanion.desktopCompanion.alwaysOnTop` | `true` | Giữ cửa sổ Desktop Companion luôn nổi trên các cửa sổ khác. |
| `animeCompanion.desktopCompanion.clickThrough` | `false` | Cho phép click xuyên qua cửa sổ Desktop Companion. |
| `animeCompanion.desktopCompanion.size` | `medium` | Kích thước cửa sổ desktop: `small` / `medium` / `large`. |
| `animeCompanion.desktopCompanion.position` | `{ "anchor": "bottom-right" }` | Vị trí khởi tạo của Desktop Companion. |
| `animeCompanion.desktopCompanion.opacity` | `1` | Độ trong suốt của Desktop Companion, từ `0.5` đến `1`. |
| `animeCompanion.desktopCompanion.downloadBaseUrl` | GitHub Releases URL | Base URL để lazy-download binary desktop companion. |
| `animeCompanion.desktopCompanion.devBinaryPath` | `""` | Đường dẫn tuyệt đối tới binary local để test Desktop Companion. |
| `animeCompanion.voiceAssets.downloadBaseUrl` | GitHub Releases URL | Base URL để tải extended voice asset zip cho `en` / `vi`. |
| `animeCompanion.voiceAssets.enableExtended` | `true` | Cho phép lazy-download extended voice assets thay vì chỉ dùng audio bundled. |
| `animeCompanion.chat.provider` | `copilot` | LLM provider cho chat: `copilot` / `anthropic` / `openai` / `gemini` / `xai` / `deepseek` / `openrouter` / `ollama`. Copilot và Ollama không cần API key. |
| `animeCompanion.chat.ollamaEndpoint` | `http://localhost:11434` | Base URL của Ollama server local. KHÔNG bao gồm `/api/chat` — path được append tự động. |
| `animeCompanion.chat.model` | `""` | Override model id cho provider hiện tại. Empty = dùng default của provider. |
| `animeCompanion.chat.personaPreset` | `cute` | Preset persona: `cute` / `professional` / `tsundere` / `energetic`. Bỏ qua khi `systemPrompt` non-empty. |
| `animeCompanion.chat.systemPrompt` | `""` | Custom system prompt thay thế hoàn toàn persona preset. |
| `animeCompanion.chat.maxTokens` | `2048` | Max tokens generate mỗi response. Gemini 2.5 thinking models cần ≥ 2048. |
| `animeCompanion.chat.temperature` | `0.7` | Sampling temperature (0 = deterministic, càng cao càng creative). |
| `animeCompanion.chat.reactionsEnabled` | `true` | Sentiment-driven Live2D reactions sau khi chat reply. |

> ⚠️ **API keys không lưu ở `settings.json`** — luôn dùng command `Anime Companion: Configure Chat Provider (API Key / Endpoint)` để lưu vào VS Code SecretStorage encrypted. Cùng command này cũng set endpoint cho Ollama.

---

## 🎮 Commands

Mở Command Palette (`Ctrl+Shift+P`) và gõ `Anime Companion`:

| Command | Mô tả |
|---|---|
| `Anime Companion: Show` / `Hide` / `Toggle` | Bật/tắt panel companion |
| `Anime Companion: Change Model` | Quick pick chọn model (✓ ở model đang chọn) |
| `Anime Companion: Reset Workspace Model` | Bỏ model per-workspace, quay về global setting |
| `Anime Companion: Change Voice` | Quick pick chọn giọng |
| `Anime Companion: Change Message Language` | Quick pick chọn ngôn ngữ bubble |
| `Anime Companion: Toggle Mute` | Bật/tắt audio |
| `Anime Companion: Toggle Cursor Chibi` | Bật/tắt chibi sprite đi theo con trỏ editor |
| `Anime Companion: Tune Cursor Chibi Position` | Chỉnh live vị trí và size của cursor chibi |
| `Anime Companion: Capture Chibi from Model` | Capture sprite PNG từ model đang render trong panel mode |
| `Anime Companion: Reset Captured Chibi (use bundled icon)` | Xoá sprite đã capture của model hiện tại |
| `Anime Companion: Start Pomodoro` / `Stop Pomodoro` | Bắt đầu / dừng Pomodoro |
| `Anime Companion: Show Stats` | Mở quick stats |
| `Anime Companion: Show Achievements` | Mở danh sách achievements |
| `Anime Companion: Show Quests` | Mở danh sách quest ngày / tuần |
| `Anime Companion: Show Profile` | Mở hồ sơ local của companion |
| `Anime Companion: Export Share Card` | Xuất thẻ chia sẻ PNG |
| `Anime Companion: Play Motion` | Chạy nhanh `TapBody` / `TapHead` / `Idle` |
| `Anime Companion: Reset Companion Position` | Reset vị trí companion trong panel mode |
| `Anime Companion: Open Settings` | Mở Settings đã filter |
| `Anime Companion: Open Chat` | Mở chat panel + focus textarea |
| `Anime Companion: Configure Chat Provider (API Key / Endpoint)` | Chọn provider → lưu API key vào SecretStorage, HOẶC set endpoint Ollama |
| `Anime Companion: New Chat Conversation` | Tạo conversation mới (reuse empty active nếu có) |
| `Anime Companion: Clear All Chat Conversations` | Xoá toàn bộ history (có confirm modal) |
| `Anime Companion: Ask Companion About Selection` | Stage code đang select rồi mở chat panel (cũng có ở editor right-click menu) |

---

## 🛠️ Phát triển

Yêu cầu: **Node.js ≥ 18** và **npm**.

```bash
npm install              # Cài dependency
npm run compile          # Build TypeScript → out/
npm run watch            # Watch mode
npm run package          # Đóng .vsix
npm run package:install  # Đóng + cài đè vào VS Code local
npm test                 # Compile + smoke test
```

Hoặc dùng script tổng hợp tự bump version + package + install:
```bash
./build-install.sh
```

Trong VS Code, nhấn `F5` để mở **Extension Development Host** với extension đã load sẵn.

### Cấu trúc

```
src/
  extension.ts          activate, status bar, command registration
  companion-view.ts     WebviewViewProvider, idle bubble timer
  companion-message-dispatcher.ts  webview ↔ extension message routing
  reactive.ts           ReactiveManager — toàn bộ event hooks
  pomodoro.ts           PomodoroManager
  stats.ts              StatsStore + achievement unlock
  models.ts             MODEL_MAP + workspace model
  model-downloader.ts   Lazy download/extract model zip
  model-server.ts       Local HTTP server cho model assets
  git-ops.ts            pull/push/commit có feedback
  messages.ts           Message bank + i18n + custom phrases
  cursor-chibi.ts       Cursor chibi sprite manager
  log.ts                Output channel logger
  chat/                 AI chat module (v0.3.0+)
    chat-manager.ts        Orchestrator: provider routing + streaming
    secrets.ts             SecretStorage wrapper cho API keys
    persona.ts             Preset system prompts
    sentiment.ts           Sentiment heuristic → Live2D mood/motion
    conversation-store.ts  Multi-conversation file store
    context-builder.ts     Pack selection / active file / #mention
    sse-parser.ts          Server-Sent Events parser
    llm-provider.ts        Interface + factory
    providers/
      anthropic.ts · openai-compatible.ts · gemini.ts · copilot.ts · ollama.ts

media/
  webview/              Runtime webview (đã tách module)
    main.js · core.js · interaction.js
    audio.js · expression.js · ui.js
    chat.js · chat.css           Chat panel UI
    cursor-chibi.css             Cursor chibi tuning widget (isolated)
  audio/{ja,vi,en}/     MP3 cho từng ngôn ngữ
  messages/             Bubble text i18n
  live2d/               Cubism model assets
  lib/                  pixi-live2d-display + Cubism core
```

---

## 📚 Tài liệu

- [README.md](../README.md) — Phiên bản English.
- [README.ja.md](README.ja.md) — Phiên bản 日本語.
- [FEATURES.md](../FEATURES.md) — Mô tả chi tiết toàn bộ tính năng đã ship.
- [MODELS.md](../MODELS.md) — Thông tin model bundled, lazy download, custom local models.
- [CHANGELOG.md](../CHANGELOG.md) — Lịch sử thay đổi các version.
- [PLAN.md](../PLAN.md) — Roadmap (sprint hiện tại, ngắn hạn, trung hạn, vision).
- [PLAN_v0.3.1.md](PLAN_v0.3.1.md) — Implementation plan v0.3.1 + work defer cho v0.4.0.
- [CHECKLIST.md](../CHECKLIST.md) — Tiến độ từng task.
- [DECISIONS.md](../DECISIONS.md) — Ghi chú kiến trúc + technical decisions.
- [MODEL_LICENSE_AUDIT.md](../MODEL_LICENSE_AUDIT.md) — Ghi chú license/re-distribution cho model và audio.

---

## 📜 License

[MIT License](../LICENSE).

Live2D Cubism SDK, các model Live2D, audio VoiceVox, và extended voice assets generated via ElevenLabs có license riêng. Các model không có quyền redistribute rõ ràng không còn được ship trong extension; nếu user tự tải về để dùng local thì cấu hình qua `animeCompanion.customModelRoots` hoặc `animeCompanion.customModels` — xem [MODEL_LICENSE_AUDIT.md](../MODEL_LICENSE_AUDIT.md).

---

## 💖 Credit

- **Live2D Cubism Core SDK** — Live2D Inc.
- **Bundled / standard models:** Hiyori, Haru, Mao, Miara (Live2D Sample).
- **User-added local models:** do người dùng tự tải và tự chịu trách nhiệm license khi thêm qua `animeCompanion.customModelRoots` hoặc `animeCompanion.customModels`.
- **Audio:** VoiceVox (Shikoku Metan) cho `ja`; `vi` / `en` dùng bundled audio và extended voice assets từ ElevenLabs.

Made with 🌸 by [xShiroeNguyenx](https://github.com/xShiroeNguyenx).
