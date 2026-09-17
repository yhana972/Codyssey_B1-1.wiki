# NAHYEON // DEV.POOL Wiki

> 이 Wiki는 포트폴리오의 기능을 나열하기보다 **왜 이렇게 설계했는지**, **어떻게 동작하는지**, **현재 한계와 확장 방향은 무엇인지** 설명하기 위한 발표용 문서입니다.

## 프로젝트 한 줄 소개

HTML, CSS, Vanilla JavaScript만으로 제작한 반응형 포트폴리오입니다.

수영장의 Lane을 개발 경험의 영역에 빗대어  
**Client / XR → Web / App → Service / AI**로 확장되는 흐름을 표현했습니다.

## 핵심 기술

- Semantic HTML
- CSS Custom Properties
- Mobile First Responsive Design
- Flexbox / CSS Grid
- Vanilla JavaScript
- 단일 `STATE` 객체
- GitHub REST API
- Formspree
- IntersectionObserver
- localStorage
- Accessibility 기본 대응
- GitHub Pages

## 전체 동작 구조

```text
사용자 Event
↓
STATE 변경
↓
Render 함수
↓
DOM / CSS 상태 변경
↓
화면 반영
```

이 구조를 Theme, Mobile Menu, Project Filter, Contact Form에 반복적으로 적용했습니다.

## 발표 추천 순서

```text
1. 결과 화면
2. Responsive Layout
3. STATE 구조
4. Theme / Interaction
5. GitHub API
6. Contact Form
7. Accessibility / Performance
8. Limits / Future Improvements
```

## Wiki 바로가기

- [01. Architecture & STATE](01-Architecture-and-State)
- [02. Responsive Layout](02-Responsive-Layout)
- [03. Theme & Interaction](03-Theme-and-Interaction)
- [04. GitHub API](04-GitHub-API)
- [05. Contact Form](05-Contact-Form)
- [06. Accessibility & Performance](06-Accessibility-and-Performance)
- [07. Limits & Future Improvements](07-Limits-and-Future-Improvements)

---

## 발표 시작 멘트 예시

이 프로젝트는 단순히 화면을 만드는 것보다,  
프레임워크 없이 브라우저에서 **이벤트가 상태를 바꾸고 그 상태가 다시 화면에 반영되는 흐름**을 직접 구현해보는 데 중점을 뒀습니다.

그래서 반응형 레이아웃, Theme, API 상태 처리, Form Validation을 모두 같은 관점에서 설명할 수 있도록 구조를 정리했습니다.
