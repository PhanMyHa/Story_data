# Template_Dynamic

Tranh "động": tô xong thì animation (Lottie) chạy trên tranh ở màn Result.

```
Template_Dynamic/<key>/
  <key>.svg                  tranh paint-by-number (viewBox 2048x2048, id vùng = r<regionId>)
  thumbnail/<key>.webp       thumbnail (+ thumbnail/mode/<key>_mode_1.webp)
  dynamic/data.json          Lottie (canvas 2048x2048)
  dynamic/images/img_N.png   sprite của Lottie
  dynamic/lottie_layer.bin   mỗi dòng = các regionId phải tô xong để layer Lottie đó hiện (app hiện chưa dùng)
remote_config/
  data_relax_paint_dynamic_patterns.json   -> THÊM vào cuối mảng Remote Config `data_relax_paint_v7`
  data_dynamic_paint_v1.json               -> Remote Config key MỚI `data_dynamic_paint_v1`
```

Tạo lại: `python add_dynamic_templates.py <thư mục chứa các pack đã giải nén>`.
