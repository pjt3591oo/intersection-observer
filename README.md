# IntersectionObserver 예제

JavaScript Web API인 IntersectionObserver의 사용법을 보여주는 간단한 예제입니다.

## 실행 방법

```bash
open index.html
```

또는 브라우저에서 `index.html` 파일을 직접 열어주세요.

## IntersectionObserver란?

요소가 뷰포트(또는 지정된 루트 요소)와 교차하는지 비동기적으로 감시하는 API입니다.

### 주요 사용 사례

- 이미지 lazy loading
- 무한 스크롤 구현
- 스크롤 애니메이션
- 광고 노출 추적

## 기본 사용법

```javascript
// 1. 콜백 함수 정의
const callback = (entries, observer) => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      // 요소가 화면에 보임
      console.log('보임:', entry.target);
    }
  });
};

// 2. 옵션 설정
const options = {
  root: null,         // 뷰포트 기준 (null = 브라우저 뷰포트)
  rootMargin: '0px',  // 루트 요소 마진
  threshold: 0.5      // 50% 보일 때 콜백 실행
};

// 3. Observer 생성 및 감시 시작
const observer = new IntersectionObserver(callback, options);
observer.observe(document.querySelector('.target'));
```

## 옵션 설명

| 옵션 | 타입 | 설명 |
|------|------|------|
| `root` | Element \| null | 교차를 감시할 기준 요소. null이면 브라우저 뷰포트 |
| `rootMargin` | string | root 요소의 마진. CSS margin 형식 (예: "10px 20px") |
| `threshold` | number \| number[] | 콜백 실행 기준 비율. 0~1 사이 값 또는 배열 |

## Entry 객체 주요 속성

| 속성 | 타입 | 설명 |
|------|------|------|
| `isIntersecting` | boolean | 요소가 보이는지 여부 |
| `intersectionRatio` | number | 보이는 비율 (0~1) |
| `target` | Element | 감시 중인 DOM 요소 |
| `boundingClientRect` | DOMRect | 요소의 위치/크기 정보 |

## 메서드

```javascript
// 요소 감시 시작
observer.observe(element);

// 특정 요소 감시 중단
observer.unobserve(element);

// 모든 감시 중단
observer.disconnect();
```

## 브라우저 지원

모든 최신 브라우저에서 지원됩니다.

- Chrome 51+
- Firefox 55+
- Safari 12.1+
- Edge 15+

## 참고 자료

- [MDN - IntersectionObserver](https://developer.mozilla.org/ko/docs/Web/API/Intersection_Observer_API)
