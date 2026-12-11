# Chroma1-HD (Uncensored) + FLUX 3 Image Klein — ComfyUI Studio on Kaggle T4 x2

Chạy cả 2 mô hình tạo ảnh **Chroma1-HD (`Q8_0`, Uncensored)** và **FLUX 3 Image Klein (`Q8_0`, 16 bước siêu nhanh)** qua giao diện web **ComfyUI** mở từ **Cloudflare Tunnel** trên **Kaggle GPU T4 x2** — **không cần `HF_TOKEN`**, kèm sẵn 2 workflow JSON đã kiểm chứng chạy nét trên Tesla T4 (`1024x1024`).

---

## 🔗 Liên kết Kaggle (Tất cả đều Public)

### Notebooks
| Notebook | Liên kết | Mô tả |
|---|---|---|
| **Fast-Boot Studio (Khuyên dùng)** | [huylmhuhu/chroma1-hd-flux3-comfyui-fastboot](https://www.kaggle.com/code/huylmhuhu/chroma1-hd-flux3-comfyui-fastboot) | Gắn sẵn 5 Public Datasets, giải nén & copy sang `/tmp` SSD, **không tải lại 28.34 GiB từ Hugging Face** |
| **Live Studio (Tải từ HF)** | [huylmhuhu/chroma1-hd-flux3-comfyui-studio-live](https://www.kaggle.com/code/huylmhuhu/chroma1-hd-flux3-comfyui-studio-live) | Tải trực tiếp 6 file model từ Hugging Face vào `/tmp` (không cần gắn Dataset) |

### 5 Public Datasets cho Fast-Boot (`28.34 GiB` models + runtime)
| Dataset | Liên kết | Nội dung |
|---|---|---|
| **Runtime & Workflows** | [huylmhuhu/comfyui-gguf-t4-runtime-bin](https://www.kaggle.com/datasets/huylmhuhu/comfyui-gguf-t4-runtime-bin) | `ComfyUI` + `ComfyUI-GGUF` + Python `wheels` + `cloudflared` + 2 workflow chuẩn |
| **FLUX 3 UNet + VAE** | [huylmhuhu/flux3-klein-unet-vae-pack](https://www.kaggle.com/datasets/huylmhuhu/flux3-klein-unet-vae-pack) | `FLUX-3-Image-Klein-Q8_0.gguf` (`5.58 GiB`) + `flux3_klein_ae.safetensors` (`0.31 GiB`) |
| **FLUX 3 CLIP** | [huylmhuhu/flux3-klein-clip-pack](https://www.kaggle.com/datasets/huylmhuhu/flux3-klein-clip-pack) | `qwen3vl_4b_bf16.safetensors` (`8.27 GiB`) |
| **Chroma1-HD CLIP + VAE** | [huylmhuhu/chroma1-hd-clip-vae-pack](https://www.kaggle.com/datasets/huylmhuhu/chroma1-hd-clip-vae-pack) | `t5xxl_fp8_e4m3fn_scaled.safetensors` (`4.80 GiB`) + `chroma_flux1_ae.safetensors` (`0.31 GiB`) |
| **Chroma1-HD UNet** | [huylmhuhu/chroma1-hd-unet-pack](https://www.kaggle.com/datasets/huylmhuhu/chroma1-hd-unet-pack) | `Chroma1-HD-Q8_0.gguf` (`9.07 GiB`) |

---

## ⚡ Cách chạy & Tạo ảnh trong 3 bước

1. Mở **[chroma1-hd-flux3-comfyui-fastboot](https://www.kaggle.com/code/huylmhuhu/chroma1-hd-flux3-comfyui-fastboot)** → bấm **Edit** (hoặc **Copy & Edit** nếu dùng tài khoản Kaggle khác).
2. Trong **Settings** bên phải:
   - **Accelerator:** `GPU T4 x2`
   - **Internet:** `On`
3. Bấm **Run All** (chế độ Interactive bỏ qua hàng chờ Batch). Khi màn hình hiện link `https://<random>.trycloudflare.com`:
   - Mở link ở **tab trình duyệt mới**.
   - Bấm icon **Workflows** ở thanh bên trái → mở **`01_Chroma1-HD_Uncensored.json`** hoặc **`02_FLUX3-Klein_Fast_16step.json`**.
   - Sửa prompt trong ô **`CLIP Text Encode`** → bấm **Run**!

---

## 🎨 So sánh 2 Model & Workflow dựng sẵn

| Tiêu chí | `01_Chroma1-HD_Uncensored.json` | `02_FLUX3-Klein_Fast_16step.json` |
|---|---|---|
| **UNet** | `Chroma1-HD-Q8_0.gguf` (`9.07 GiB`) | `FLUX-3-Image-Klein-Q8_0.gguf` (`5.58 GiB`) |
| **Text Encoder** | `t5xxl_fp8_e4m3fn_scaled.safetensors` (`chroma`) | `qwen3vl_4b_bf16.safetensors` (`flux3`) |
| **VAE** | `chroma_flux1_ae.safetensors` | `flux3_klein_ae.safetensors` |
| **Steps / CFG** | `26` steps, `CFG 3.8` (`euler` / `BetaSamplingScheduler 0.45/0.45`) | `16` steps, `CFG 1.0` (`euler` / `simple`) |
| **Negative Prompt** | Hỗ trợ đầy đủ | Không cần (để trống) |
| **Thế mạnh** | Uncensored từ gốc (Apache 2.0), bám prompt chi tiết | Tạo ảnh siêu nhanh, ánh sáng/bố cục đẹp |

---

## 🛠️ Cấu trúc thư mục

```text
.
├── fastboot/
│   ├── chroma-flux3-fastboot.ipynb           # Notebook Fast-Boot gắn sẵn 5 Public Datasets
│   └── kernel-metadata.json
├── live-studio/
│   ├── chroma-flux3-comfyui-studio-live.ipynb # Notebook tải model trực tiếp từ Hugging Face
│   └── kernel-metadata.json
├── workflows/
│   ├── 01_Chroma1-HD_Uncensored.json         # Workflow Chroma1-HD 1024x1024 đã test thực tế
│   └── 02_FLUX3-Klein_Fast_16step.json       # Workflow FLUX 3 Klein 1024x1024 đã fix lỗi đen ảnh T4
└── README.md
```

---

## 🔧 Các lỗi đặc thù trên Tesla T4 (`sm_75`) đã được xử lý sẵn

1. **Fix lỗi xuất ảnh đen 100% ở FLUX 3 Klein (`4.4 KB` PNG):**
   - Nguyên nhân: cờ `--force-fp16` làm `AutoencoderKL` và `Flux3` UNet bị tràn số (`NaN`) khi chạy `float16` trên Tesla T4.
   - Cách xử lý đã tích hợp: bỏ `--force-fp16`, bật `--fp32-vae` khi chạy `main.py`, đồng thời cấu hình trong workflow `UnetLoaderGGUFAdvanced` (`bfloat16`/`bfloat16`) → `ModelComputeDtype` (`bf16`) và `VAEComputeDtype` (`fp32`).
2. **Fix lỗi `HTTP 403 Forbidden` khi mở Cloudflare Tunnel từ tab Kaggle:**
   - Nguyên nhân: middleware `create_origin_only_middleware()` của ComfyUI chặn request có `Sec-Fetch-Site: cross-site`.
   - Cách xử lý đã tích hợp: truyền `--enable-cors-header "*"` khi khởi chạy ComfyUI.
3. **Tránh lag `mmap` trên `/kaggle/input`:**
   - Notebook Fast-Boot copy song song các file model từ `/kaggle/input` sang `/tmp` NVMe SSD trước khi chạy ComfyUI (tự động fallback symlink nếu dung lượng `/tmp` hạn chế).
4. **Giới hạn `/kaggle/working` (19.5 GiB):**
   - Toàn bộ cache, model và ảnh xuất (`/tmp/comfy_out`) được giữ ở `/tmp` để không tràn `/kaggle/working`.
