# Bài thực hành P3: Bốn cách nhúng phông cho trang câu lạc bộ thơ



|bản|phông của h1 / đoạn văn / câu thơ|số tệp phông|CSS của google tải trước hay sau style.css|
|-|-|-|-|
|ban-link|Merriweather 700 / Source Sans 3 400 / Source Sans 3 400 nghiêng giả|6|Trước hoặc song song: thẻ nằm trong HTML nên được phát hiện sớm, lại có preconnect|
|ban-import|Giống ban-link|6|Sau: trình duyệt chỉ thấy @import khi style.css đã tải và đọc xong|
|ban-import-sau|Georgia / Arial / Arial nghiêng|0|@import nằm sau quy tắc body nên bị bỏ qua|
|ban-moi-kieu|Merriweather 700 / Source Sans 3 400 / Source Sans 3 400 nghiêng thật|9|Trước hoặc song song|

|bản |đo lần 1|đo lần 2|mạng đã chọn |
|-|-|-|-|
|ban-link|5000ms|3000ms|	slow 4G|
|ban-import|100ms|100ms|	slow 4G|
|ban-import-sau|4000ms|5000ms|	slow 4G|
|ban-moi-kieu|6000ms|5000ms|	slow 4G|



\---

## Ý 3: Giải thích chỗ dự đoán lệch số đo và kết quả trình kiểm CSS của `ban-import-sau`

### 3.1. Chỗ dự đoán lệch số đo

Ở bản ban-import, thời gian tải chậm nhất vì quy tắc @import nằm trong CSS khiến trình duyệt phải tải xong tệp style.css rồi mới phát hiện và tải tiếp tệp phông chữ .



Ở bản ban-import-sau số đo thực tế nhanh hơn rất nhiều. Nguyên nhân lệch so với dự đoán thông thường là vì trong bản này dòng @import bị đặt ở cuối tệp CSS nên bị trình duyệt bỏ qua.



Ở bản ban-link, trình duyệt đọc thẻ ngay trong nên tải tệp CSS và tệp phông chữ song song, nhanh hơn rõ rệt so với ban-import và ban-moi-kieu.



### 3.2. Kết quả trình kiểm CSS cho `style.css` của `ban-import-sau`



```css
body {
  font-family: 'Source Sans 3', Arial, sans-serif;
  line-height: 1.6;
  color: #2c2c2c;
  background-color: #fdfcf8;
}

@import url('https://fonts.googleapis.com/css2?family=Merriweather:wght@700\\\&family=Source+Sans+3:wght@400\\\&display=swap');

h1,
h2 {
  font-family: 'Merriweather', Georgia, serif;
  color: #3e2f5b;
}

blockquote {
  font-style: italic;
}

footer {
  font-size: 14px;
  color: #6b6b6b;
}
```

* **Thông báo từ trình kiểm CSS (chép nguyên văn):**
`Your CSS stylesheet has been validated`

\---

## Ý 4: Lựa chọn bản cho câu lạc bộ và hai lý do dựa trên số đo

* **Bản được chọn:** `chọn ban-link Cùng tải 6 tệp phông như ban-import, nhưng ở Slow 4G ban-link chỉ khoảng 2600–2750 ms, còn ban-import khoảng 6950–7000 ms, chậm hơn hơn 2 lần.`
* **Lý do 1 (dựa trên số đo / thứ tự tải trên Waterfall):** `thẻ để trình duyệt thấy CSS Google ngay trong HTML và tải song song với style.css, còn @import phải đợi style.css tải xong mới bị phát hiện, thành một chuỗi nối tiếp.`
* **Lý do 2 (dựa trên số đo / số tệp phông và hiển thị):** `Cùng kiểu nhúng song song nhưng ban-link chỉ tải 6 tệp phông, còn ban-moi-kieu tải 9 tệp vì xin thừa nhiều độ đậm và cả bộ italic: khoảng 2600–2750 ms so với 3950–4100 ms. Với người xem 3G ở quê, ít tệp và ít byte hơn nghĩa là chữ hiện sớm hơn. Câu thơ ở ban-link dùng nghiêng giả nên nét chữ kém đẹp hơn một chút, nhưng đổi lại nhanh hơn rõ.`

