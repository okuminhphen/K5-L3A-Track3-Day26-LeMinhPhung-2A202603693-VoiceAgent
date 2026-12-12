# Python 3.12 — Danh sách (`list`)

Tài liệu hỏi đáp cho người mới học Python. Nội dung được diễn giải từ [Python Tutorial — More on Lists](https://docs.python.org/3.12/tutorial/datastructures.html#more-on-lists), [Sequence Types](https://docs.python.org/3.12/library/stdtypes.html#sequence-types-list-tuple-range) và [Python Tutorial — Lists](https://docs.python.org/3.12/tutorial/introduction.html#lists).

## Tạo danh sách rỗng bằng ngoặc vuông

Cặp ngoặc vuông không chứa phần tử, `[]`, tạo một danh sách rỗng. Gọi `list()` không đối số cũng tạo một danh sách rỗng.

## Truy cập phần tử bằng chỉ số âm

Chỉ số âm đếm từ cuối danh sách. `a[-1]` lấy phần tử cuối cùng, `a[-2]` lấy phần tử áp cuối. Truy cập một chỉ số không tồn tại gây `IndexError`.

## Cắt lát danh sách và cận phải

`a[i:j]` lấy một danh sách mới từ chỉ số `i` đến trước `j`, nên không bao gồm phần tử ở `j`. Có thể bỏ cận đầu hoặc cận cuối để cắt từ đầu hoặc đến hết danh sách.

## Append thêm một phần tử vào cuối

`a.append(x)` thêm `x` làm đúng một phần tử ở cuối. Nếu `x` là một list con (danh sách con) thì cả list con được đưa vào như một phần tử. Phương thức sửa trực tiếp `a` và trả về `None`.

## Extend nối từng phần tử của một dãy

`a.extend(iterable)` lấy từng phần tử từ đối tượng có thể lặp và thêm vào cuối `a`. Ví dụ, mở rộng danh sách chứa số 1 bằng dãy 2, 3 tạo danh sách 1, 2, 3. Phương thức trả về `None`.

## Insert chèn vào trước một vị trí

`a.insert(i, x)` chèn `x` ngay trước phần tử hiện có tại vị trí `i`. Ví dụ, chỉ số 0 đưa phần tử mới lên đầu danh sách.

## Remove xoá lần xuất hiện đầu tiên theo giá trị

`a.remove(x)` tìm phần tử đầu tiên bằng `x` và xoá phần tử đó. Các lần xuất hiện còn lại được giữ. Nếu không tìm thấy giá trị, Python báo `ValueError`.

## Pop lấy ra và trả về phần tử đã xoá

`a.pop(i)` xoá phần tử theo chỉ số `i` và trả về giá trị vừa lấy ra. Gọi `pop()` mà không truyền chỉ số sẽ lấy phần tử cuối. Danh sách rỗng hoặc chỉ số không hợp lệ gây `IndexError`.

## Clear dọn sạch danh sách hiện tại

`a.clear()` xoá toàn bộ phần tử ngay trên danh sách hiện tại. Mọi biến đang trỏ đến cùng danh sách đều thấy nó rỗng. Phương thức trả về `None`.

## Index tìm vị trí đầu tiên của một giá trị

`a.index(x)` trả về chỉ số, tính từ 0, của phần tử đầu tiên bằng `x`. Nếu không có giá trị đó, Python báo `ValueError`.

## Count đếm số lần một giá trị xuất hiện

`a.count(x)` đếm bao nhiêu phần tử bằng `x`. Hàm trả về 0 nếu không có phần tử nào bằng `x`.

## Sort sắp xếp tại chỗ và Sorted tạo danh sách mới

`a.sort()` sắp xếp trực tiếp danh sách `a` và trả về `None`. `sorted(a)` trả về danh sách mới đã sắp xếp và giữ nguyên thứ tự của `a`. Dùng `reverse=True` nếu muốn sắp xếp giảm dần.

## Reverse đảo ngược thứ tự hiện có

`a.reverse()` đảo thứ tự của các phần tử trong chính danh sách hiện tại và trả về `None`. Nó không so sánh giá trị để sắp xếp.

## Copy sao chép nông danh sách lồng nhau

`a.copy()` tạo danh sách ngoài mới, nhưng các phần tử bên trong vẫn được tham chiếu chung. Nếu một phần tử là danh sách con và bạn sửa danh sách con đó, cả hai bản ngoài đều thấy thay đổi.

## List comprehension tạo danh sách bằng biểu thức

List comprehension kết hợp biểu thức tạo giá trị và vòng lặp trong một cặp ngoặc vuông. Ví dụ, `[x * x for x in a]` tạo danh sách bình phương. Thêm `if` phía sau vòng lặp để lọc phần tử đầu vào.

## List làm ngăn xếp LIFO

Dùng `append()` để đẩy vào cuối và `pop()` để lấy từ cuối. Phần tử được đưa vào sau cùng sẽ được lấy ra trước, theo nguyên tắc LIFO.
