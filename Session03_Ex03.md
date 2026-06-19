1. Phân tích lý do thất bại của prompt thô: "Code này có chạy được không?"

Prompt "Code này có chạy được không?" thất bại vì quá ngắn, mơ hồ và không xác định rõ mục tiêu đánh giá. Khi nhận được câu hỏi này, AI thường ưu tiên kiểm tra:

Mã có đúng cú pháp Java hay không.
Có thể biên dịch được hay không.
Luồng thực thi thông thường (happy path) có hoạt động hay không.

Trong khi đó, prompt không yêu cầu AI:

Phân tích các trường hợp biên (edge cases).
Thực hiện tư duy kiểm thử (testing mindset).
Tìm lỗi runtime có thể xảy ra.
Kiểm tra dữ liệu đầu vào bất thường như null, danh sách rỗng hoặc dữ liệu không hợp lệ.
Đề xuất phương án sửa lỗi và kiểm thử.

Do thiếu bối cảnh và vai trò chuyên môn, AI có xu hướng trả lời ở mức độ bề mặt rằng chương trình "chạy được" vì mã nguồn hợp lệ về mặt cú pháp. Kết quả là AI bỏ sót các lỗi logic quan trọng:

Trường hợp 1: numbers == null
calculateAverage(null);

Khi vòng lặp:

for (int num : numbers)

được thực thi, chương trình sẽ phát sinh:

NullPointerException
Trường hợp 2: numbers.isEmpty()
calculateAverage(new ArrayList<>());

Khi thực hiện:

sum / numbers.size()

thì:

numbers.size() == 0

dẫn tới phép chia cho 0.

Mặc dù kết quả của phép chia với kiểu double có thể trả về NaN, đây vẫn là một lỗi logic nghiêm trọng vì giá trị trung bình của tập dữ liệu rỗng không có ý nghĩa nghiệp vụ.

Tóm lại, prompt thất bại vì nó chỉ yêu cầu xác nhận khả năng chạy của chương trình thay vì yêu cầu AI thực hiện code review, kiểm thử biên, phân tích lỗi runtime và đánh giá độ tin cậy của mã nguồn.

2. Prompt tối ưu mới (Áp dụng cấu trúc 5 thành phần)
# Vai trò (Role)

Bạn là một Chuyên gia Kiểm thử phần mềm (Senior QA Engineer) và Java Code Reviewer với hơn 10 năm kinh nghiệm phát hiện lỗi logic, lỗi runtime và các trường hợp biên có thể làm sập hệ thống.

# Bối cảnh (Context)

Tôi đang đánh giá chất lượng mã nguồn Java của một lập trình viên tập sự. Mục tiêu không phải chỉ kiểm tra cú pháp mà còn phải tìm các lỗi logic tiềm ẩn, lỗi runtime và các edge case có thể gây ra lỗi trong môi trường thực tế.

# Nhiệm vụ (Task)

Hãy phân tích đoạn mã Java dưới đây:

```java
public class AverageCalculator {

    public static double calculateAverage(List<Integer> numbers) {

        int sum = 0;

        for (int num : numbers) {

            sum += num;

        }

        return (double) sum / numbers.size();

    }

}
```

Thực hiện đầy đủ các yêu cầu sau:

1. Giải thích chức năng của đoạn mã.
2. Phân tích tất cả các lỗi logic, lỗi runtime và rủi ro tiềm ẩn.
3. Xác định các trường hợp biên (edge cases) có thể làm chương trình thất bại.
4. Mô tả hậu quả của từng lỗi.
5. Đề xuất cách xử lý phù hợp theo chuẩn Java hiện đại.
6. Viết lại phiên bản mã nguồn đã sửa lỗi hoàn chỉnh.
7. Áp dụng nguyên tắc defensive programming.
8. Sử dụng exception phù hợp nếu đầu vào không hợp lệ.

# Yêu cầu đầu ra (Output Requirements)

Trình bày theo thứ tự:

* Phân tích lỗi
* Danh sách edge cases
* Bảng mô tả nguyên nhân và hậu quả
* Mã nguồn Java đã sửa hoàn chỉnh
* Giải thích các thay đổi

Sau đó tạo bộ kiểm thử JUnit 5 đầy đủ bao gồm tối thiểu các test case:

* numbers = null
* numbers rỗng
* numbers có 1 phần tử
* numbers có nhiều phần tử
* numbers chứa số âm
* numbers chứa giá trị 0
* numbers chứa giá trị lớn có nguy cơ tràn số

# Ràng buộc (Constraints)

* Chỉ sử dụng API chính thức của Java Standard Library.
* Mã nguồn phải biên dịch được trên Java 17.
* Không được bỏ qua bất kỳ trường hợp biên nào.
* Không được chỉ đánh giá cú pháp; phải ưu tiên tìm lỗi logic và lỗi runtime.
* Mọi nhận xét phải giải thích rõ nguyên nhân kỹ thuật.
3. Kết quả trả về của AI
1. Phân tích lỗi
Chức năng của đoạn mã

Hàm calculateAverage() nhận vào một danh sách số nguyên (List<Integer>) và thực hiện:

Duyệt toàn bộ phần tử trong danh sách.
Cộng dồn các giá trị vào biến sum.
Chia tổng cho số lượng phần tử trong danh sách.
Trả về giá trị trung bình dưới dạng double.
public static double calculateAverage(List<Integer> numbers) {

    int sum = 0;

    for (int num : numbers) {
        sum += num;
    }

    return (double) sum / numbers.size();
}
Lỗi Runtime 1: NullPointerException khi numbers = null
Nguyên nhân

Nếu người dùng gọi:

calculateAverage(null);

thì vòng lặp:

for (int num : numbers)

sẽ cố gắng duyệt một đối tượng null.

Kết quả:

java.lang.NullPointerException
Vì sao nguy hiểm
Chương trình dừng đột ngột.
Không cung cấp thông tin rõ ràng về nguyên nhân đầu vào sai.
Khó debug trong môi trường production.
Lỗi Logic 2: Danh sách rỗng
Ví dụ
calculateAverage(List.of());

Sau vòng lặp:

sum = 0

Tiếp theo:

return (double) sum / numbers.size();

Tương đương:

0.0 / 0
Kết quả thực tế

Do phép chia sử dụng số thực:

0.0 / 0

trả về:

NaN

(Không phải Exception)

Vì sao nguy hiểm

NaN sẽ âm thầm lan truyền:

double avg = calculateAverage(List.of());

System.out.println(avg > 10); // false
System.out.println(avg < 10); // false
System.out.println(avg == avg); // false

Có thể làm sai toàn bộ hệ thống tính toán phía sau.

Lỗi Runtime 3: Danh sách chứa phần tử null
Ví dụ
List<Integer> numbers = Arrays.asList(1, null, 3);

Khi thực hiện:

for (int num : numbers)

Java sẽ tự động unboxing:

Integer -> int

Đối với giá trị:

null

sẽ phát sinh:

NullPointerException
Lỗi Logic 4: Tràn số nguyên (Integer Overflow)
Ví dụ
List<Integer> numbers =
    List.of(Integer.MAX_VALUE, Integer.MAX_VALUE);

Tổng mong muốn:

2147483647 + 2147483647
=
4294967294

Nhưng biến:

int sum

chỉ chứa tối đa:

2147483647

Kết quả:

sum = -2

(do overflow)

Trung bình:

-2 / 2
=
-1

Hoàn toàn sai.

Vì sao nguy hiểm
Không phát sinh Exception.
Sai dữ liệu nhưng khó phát hiện.
Rất nguy hiểm với hệ thống tài chính hoặc thống kê.
Lỗi Thiết kế 5: Không kiểm tra dữ liệu đầu vào

Hàm hiện tại giả định rằng:

numbers != null
numbers không rỗng
numbers không chứa null

Đây là giả định không an toàn.

Theo nguyên tắc Defensive Programming:

Không bao giờ tin tưởng dữ liệu đầu vào.

2. Danh sách Edge Cases
STT	Edge Case	Kết quả hiện tại
1	numbers = null	NullPointerException
2	numbers = List.of()	NaN
3	numbers chứa null	NullPointerException
4	1 phần tử	Hoạt động
5	Nhiều phần tử	Hoạt động
6	Chứa số âm	Hoạt động
7	Chứa số 0	Hoạt động
8	Integer.MAX_VALUE	Có nguy cơ overflow
9	Integer.MIN_VALUE	Có nguy cơ overflow
10	Nhiều số rất lớn	Overflow nghiêm trọng
11	Hàng triệu phần tử	Tốn thời gian nhưng vẫn đúng
12	Toàn số âm lớn	Overflow âm
3. Bảng nguyên nhân và hậu quả
Vấn đề	Nguyên nhân kỹ thuật	Hậu quả
NullPointerException	numbers = null	Chương trình dừng
NullPointerException	Phần tử null bị auto-unboxing	Chương trình dừng
NaN	Chia cho 0.0 khi list rỗng	Sai kết quả âm thầm
Integer Overflow	Biến sum dùng int	Trung bình sai
Thiếu validation	Không kiểm tra dữ liệu đầu vào	Hệ thống không ổn định
Defensive Programming yếu	Tin tưởng dữ liệu caller	Dễ phát sinh lỗi production
4. Mã nguồn Java đã sửa hoàn chỉnh

Java 17 - chỉ dùng Standard Library.

import java.util.List;
import java.util.Objects;

public final class AverageCalculator {

    private AverageCalculator() {
        throw new AssertionError("Utility class");
    }

    public static double calculateAverage(List<Integer> numbers) {

        Objects.requireNonNull(
                numbers,
                "numbers must not be null"
        );

        if (numbers.isEmpty()) {
            throw new IllegalArgumentException(
                    "numbers must not be empty"
            );
        }

        long sum = 0L;

        for (Integer number : numbers) {

            if (number == null) {
                throw new IllegalArgumentException(
                        "numbers must not contain null elements"
                );
            }

            sum += number;
        }

        return (double) sum / numbers.size();
    }
}
5. Giải thích các thay đổi
Sử dụng Objects.requireNonNull()
Objects.requireNonNull(numbers);

Giúp phát hiện lỗi ngay khi đầu vào là null.

Kiểm tra danh sách rỗng
if (numbers.isEmpty())

Ngăn việc tạo ra:

NaN
Kiểm tra phần tử null
if (number == null)

Ngăn lỗi auto-unboxing.

Đổi int thành long

Trước:

int sum

Sau:

long sum

Giảm đáng kể nguy cơ overflow.

Ví dụ:

2_147_483_647
+
2_147_483_647
=
4_294_967_294

long vẫn lưu được.

Utility Class Pattern
private AverageCalculator()

Ngăn việc khởi tạo đối tượng không cần thiết.

6. Bộ kiểm thử JUnit 5 đầy đủ
import org.junit.jupiter.api.Test;

import java.util.Arrays;
import java.util.List;

import static org.junit.jupiter.api.Assertions.*;

class AverageCalculatorTest {

    @Test
    void shouldThrowExceptionWhenListIsNull() {

        assertThrows(
                NullPointerException.class,
                () -> AverageCalculator.calculateAverage(null)
        );
    }

    @Test
    void shouldThrowExceptionWhenListIsEmpty() {

        assertThrows(
                IllegalArgumentException.class,
                () -> AverageCalculator.calculateAverage(List.of())
        );
    }

    @Test
    void shouldThrowExceptionWhenListContainsNull() {

        List<Integer> data =
                Arrays.asList(1, null, 3);

        assertThrows(
                IllegalArgumentException.class,
                () -> AverageCalculator.calculateAverage(data)
        );
    }

    @Test
    void shouldCalculateAverageForSingleElement() {

        double result =
                AverageCalculator.calculateAverage(
                        List.of(10)
                );

        assertEquals(10.0, result);
    }

    @Test
    void shouldCalculateAverageForMultipleElements() {

        double result =
                AverageCalculator.calculateAverage(
                        List.of(10, 20, 30)
                );

        assertEquals(20.0, result);
    }

    @Test
    void shouldCalculateAverageForNegativeNumbers() {

        double result =
                AverageCalculator.calculateAverage(
                        List.of(-10, -20, -30)
                );

        assertEquals(-20.0, result);
    }

    @Test
    void shouldCalculateAverageWhenContainsZero() {

        double result =
                AverageCalculator.calculateAverage(
                        List.of(0, 10, 20)
                );

        assertEquals(10.0, result);
    }

    @Test
    void shouldHandleLargeValuesWithoutIntOverflow() {

        double result =
                AverageCalculator.calculateAverage(
                        List.of(
                                Integer.MAX_VALUE,
                                Integer.MAX_VALUE
                        )
                );

        assertEquals(
                (double) Integer.MAX_VALUE,
                result
        );
    }

    @Test
    void shouldHandleMinAndMaxValues() {

        double result =
                AverageCalculator.calculateAverage(
                        List.of(
                                Integer.MIN_VALUE,
                                Integer.MAX_VALUE
                        )
                );

        assertEquals(-0.5, result);
    }

    @Test
    void shouldHandleLargeDataset() {

        List<Integer> numbers =
                java.util.stream.IntStream
                        .rangeClosed(1, 1_000_000)
                        .boxed()
                        .toList();

        double result =
                AverageCalculator.calculateAverage(numbers);

        assertEquals(
                500000.5,
                result
        );
    }
}
Đánh giá tổng thể

Mã nguồn ban đầu biên dịch được nhưng chưa an toàn để sử dụng trong môi trường thực tế. Các lỗi nghiêm trọng nhất là:

NullPointerException khi numbers == null.
Trả về NaN khi danh sách rỗng.
NullPointerException khi có phần tử null.
Integer Overflow làm sai kết quả mà không báo lỗi.

Phiên bản đã sửa áp dụng Defensive Programming, xử lý đầy đủ các trường hợp biên và tương thích hoàn toàn với Java 17.
