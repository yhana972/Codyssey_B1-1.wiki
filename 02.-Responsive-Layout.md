# 02. Responsive Layout

## Mobile First를 선택한 이유

기본 스타일을 Mobile 기준으로 만들고 화면이 넓어질수록 Layout을 확장했습니다.

```text
Mobile
↓
Tablet 768px
↓
Desktop 1024px
```

이 방식은 작은 화면에 필요한 기본 구조를 먼저 만들고,  
추가 공간이 생겼을 때만 복잡도를 높일 수 있다는 장점이 있습니다.

---

## Breakpoint

| 구간 | 기준 | 주요 변화 |
| --- | ---: | --- |
| Mobile | 768px 미만 | Hamburger, Skills 1열 |
| Tablet | 768px 이상 | 가로 Navigation, Skills 2열 |
| Desktop | 1024px 이상 | 3 Lane, Skills 3열 |

## Mobile 기본값

```css
.skills-grid {
    display: grid;

    grid-template-columns:
        minmax(0, 1fr);
}

.nav-list {
    display: none;
}
```

## Tablet

```css
@media (min-width: 768px) {
    .nav-list,
    .nav-list.active {
        display: flex;
        flex-direction: row;
    }

    .menu-toggle {
        display: none;
    }

    .skills-grid {
        grid-template-columns:
            repeat(
                2,
                minmax(0, 1fr)
            );
    }
}
```

## Desktop

```css
@media (min-width: 1024px) {
    .skills-grid {
        grid-template-columns:
            repeat(
                3,
                minmax(0, 1fr)
            );
    }
}
```

---

# Flexbox vs Grid

## Navigation은 왜 Flexbox?

Navigation은 아래처럼 한 방향으로 배치됩니다.

```text
Logo | About | Skills | Projects | Contact | Theme
```

즉 **1차원 정렬**에 가깝기 때문에 Flexbox가 적합합니다.

장점:

- 수평 정렬이 단순함
- `gap`으로 간격 조절이 쉬움
- `align-items`로 수직 중앙 정렬이 쉬움

---

## Projects는 왜 Grid?

Project Card는 행과 열이 함께 존재합니다.

```text
Card | Card | Card
Card | Card | Card
```

따라서 2차원 Layout에 적합한 CSS Grid를 사용했습니다.

```css
.projects-grid {
    display: grid;

    grid-template-columns:
        repeat(
            auto-fit,
            minmax(
                min(100%, 300px),
                1fr
            )
        );
}
```

`auto-fit + minmax()`를 사용하면 JavaScript에서 카드 개수를 계산하지 않아도 Browser가 공간에 맞춰 자동으로 열 수를 조절합니다.

---

## 실제 검증 Viewport

```text
375px
768px
1024px
1440px
```

확인 항목:

- Horizontal Overflow 없음
- Mobile Hamburger 정상
- Tablet Navigation 정상
- Skills 1 → 2 → 3열 변경
- Project Grid 자동 재배치
- Contact Form Overflow 없음
- Light / Dark 동일한 Layout 유지

---

## 예상 질문

### Q. 왜 768px, 1024px을 사용했나요?

모바일 / 태블릿 / 데스크톱 Layout이 실제로 바뀌는 지점을 기준으로 정했습니다.  
단순히 특정 기기 모델을 맞추기보다 콘텐츠가 자연스럽게 재배치되는 시점을 기준으로 사용했습니다.

### Q. auto-fit과 auto-fill의 차이는?

`auto-fit`은 남는 빈 Column을 접어서 실제 Card가 있는 공간을 확장합니다.  
현재처럼 Card가 화면 너비를 자연스럽게 채우길 원해서 `auto-fit`을 사용했습니다.

### Q. Grid 열 수를 Media Query로 직접 정하면 안 되나요?

가능합니다. 다만 Project Card는 `auto-fit + minmax()`를 사용하면 카드 수와 화면 폭에 더 유연하게 대응할 수 있어 해당 방식을 선택했습니다.

---

## 한 줄 설명

> Navigation은 1차원이라 Flexbox, Project Card는 2차원이라 Grid를 선택하고 Mobile First로 Layout을 확장했습니다.
