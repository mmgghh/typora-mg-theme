# Bilingual Typography Test

[TOC]

A short English paragraph with **bold**, *italic*, ~~strike~~, ==highlight==, `inline code`, a [link](https://example.com/path?x=1&y=2), and a bare URL https://example.com/a?b=1&c=2#frag.

این یک پاراگراف فارسی است که باید راست‌چین شود؛ شامل عدد ۱۲۳ و 456، `inline code`، [لینک نمونه](https://example.com/fa?x=1) و نشانی https://example.com/fa/a?b=1&c=2 است. نیم‌فاصله‌ها مثل می‌شود و نمی‌رود باید درست نمایش داده شوند.

## Mixed Heading English سلام دنیا 123

## سلام دنیا Mixed Heading 123

### Third level heading

#### Fourth level heading

##### Fifth level heading

###### Sixth level heading

## Lists

- English bullet item that is long enough to wrap onto a second line so the hanging indent and marker placement can be checked.
- مورد فارسی که به اندازه کافی طولانی است تا به خط دوم برود و تورفتگی آویزان بررسی شود.
- Mixed English سلام دنیا with text long enough to wrap onto a second line.
  - Nested فارسی تودرتو که طولانی است تا خط دوم را هم بررسی کنیم.
  - Nested English item long enough to wrap onto a second line.
    1. شماره اول فارسی
    2. Number two English
    3. شماره سوم
- [ ] Task English that is long enough to wrap onto a second line for checking.
- [x] کار فارسی انجام‌شده که طولانی است تا خط دوم هم بررسی شود.

5. Fifth English numbered item that is long enough to wrap onto a second line.
6. ششم فارسی که طولانی است تا خط دوم هم بررسی شود.
7. Seventh mixed English و فارسی.

## Quotes

> English quote that wraps to a second line so the bar placement and alignment can be checked properly.
>
> نقل قول فارسی که به خط دوم می‌رود تا میله و تورفتگی آویزان بررسی شود.
>
> Mixed English نقل قول فارسی که طولانی است تا خط دوم را هم بررسی کنیم.
>
> > Nested English quote.
> >
> > نقل قول تودرتوی فارسی.

> [!NOTE]
> Alert English text with a link https://example.com and `code`.

> [!WARNING]
> هشدار فارسی برای بررسی رنگ نوار.

## Table

| Name | نام | Value | توضیح |
| --- | --- | --- | --- |
| Alpha | آلفا | 42 | English cell |
| بتا | Beta | ۷ | توضیح فارسی که ممکن است طولانی باشد |
| `code` | کد | 1,234 | Mixed English و فارسی |

## Code and math

```python
# comment: سلام دنیا
print("hello", 123)
url = "https://example.com/a?b=1&c=2"
```

Inline math: $E = mc^2$ and Persian ریاضی $a^2 + b^2 = c^2$ با متن.

$$
\int_0^\infty e^{-x^2}\,dx = \frac{\sqrt{\pi}}{2}
$$

---

Footnote reference[^1] and final paragraph.

[^1]: English footnote text.
