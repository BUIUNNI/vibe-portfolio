# 포트폴리오 웹사이트

현대적이고 반응형인 개발자 포트폴리오 웹사이트입니다.

## 🚀 기능

- **반응형 디자인**: 모바일, 태블릿, 데스크톱 등 모든 기기에서 최적화된 경험 제공
- **부드러운 스크롤**: 섹션 간 자연스러운 이동
- **인터랙티브 애니메이션**: 스크롤 시 요소들이 부드럽게 나타남
- **모바일 네비게이션**: 햄버거 메뉴 지원
- **연락처 폼**: 사용자 친화적인 문의 양식
- **스킬 시각화**: 진행 바로 기술 스킬 표현
- **프로젝트 갤러리**: 카드 형태의 프로젝트 소개

## 📁 프로젝트 구조

```
portfolio-website/
├── index.html      # 메인 HTML 파일
├── styles.css      # 스타일시트
├── script.js       # JavaScript 인터랙션
└── README.md       # 프로젝트 문서
```

## 🛠️ 기술 스택

- **HTML5**: 시맨틱 마크업
- **CSS3**: 모던 CSS 기능 (Flexbox, Grid, CSS Variables)
- **JavaScript (Vanilla)**: DOM 조작 및 인터랙션
- **Google Fonts**: Noto Sans KR (한글 폰트)

## 📦 설치 및 실행

1. 프로젝트 디렉토리로 이동:
```bash
cd portfolio-website
```

2. `index.html` 파일을 브라우저에서 직접 열거나, 로컬 서버를 실행합니다.

### 로컬 서버 실행 (선택사항)

Python을 사용하는 경우:
```bash
python -m http.server 8000
```

Node.js의 http-server를 사용하는 경우:
```bash
npx http-server
```

3. 브라우저에서 `http://localhost:8000` 접속

## 🎨 사용 방법

### 콘텐츠 수정

1. **개인 정보 변경**: `index.html` 파일에서 이름, 이메일, 전화번호 등을 수정
2. **프로젝트 추가**: `projects` 섹션에 새 프로젝트 카드 추가
3. **스킬 업데이트**: `skills` 섹션에서 기술 스킬과 진행률 수정
4. **스타일 변경**: `styles.css` 파일에서 색상, 폰트, 레이아웃 등 커스터마이징

### 색상 테마 변경

`styles.css` 파일의 `:root` 변수를 수정하여 색상 테마를 변경할 수 있습니다:

```css
:root {
    --primary: #6366f1;        /* 주 색상 */
    --primary-dark: #4f46e5;   /* 진한 주 색상 */
    --secondary: #8b5cf6;      /* 보조 색상 */
    --dark: #1e293b;           /* 어두운 텍스트 */
    --light: #f8fafc;          /* 밝은 배경 */
    --gray: #64748b;           /* 회색 텍스트 */
    --white: #ffffff;          /* 흰색 */
}
```

## 📱 반응형 브레이크포인트

- **모바일**: 480px 이하
- **태블릿**: 481px ~ 768px
- **데스크톱**: 769px 이상

## 🔧 커스터마이징

### 프로필 이미지 변경

`about` 섹션의 `image-placeholder`를 실제 프로필 이미지로 교체:

```html
<div class="about-image">
    <img src="path/to/your-image.jpg" alt="프로필 이미지" class="profile-image">
</div>
```

### 프로젝트 이미지 추가

프로젝트 카드에 실제 프로젝트 이미지를 추가:

```html
<div class="project-image">
    <img src="path/to/project-image.jpg" alt="프로젝트 이미지">
</div>
```

### 연락처 폼 백엔드 연동

현재 폼은 프론트엔드만 구현되어 있습니다. 실제로 메일을 보내려면 백엔드 서비스가 필요합니다:

- Formspree
- EmailJS
- Netlify Forms
- 또는 직접 백엔드 API 구현

## 🌐 배포

### GitHub Pages

1. GitHub에 리포지토리 생성
2. 파일 업로드
3. Settings > Pages에서 소스 설정
4. `https://username.github.io/repository-name`에서 접속

### Netlify

1. Netlify 계정 생성
2. 프로젝트 디렉토리 드래그 앤 드롭
3. 자동으로 배포됨

### Vercel

1. Vercel 계정 생성
2. 프로젝트 임포트
3. 자동으로 배포됨

## 📝 라이선스

이 프로젝트는 개인 포트폴리오용으로 자유롭게 수정 및 사용할 수 있습니다.

## 🤝 기여

버그 리포트나 기능 제안은 환영합니다!

## 📧 연락처

프로젝트에 대한 문의사항은 포트폴리오의 연락처 섹션을 통해 연락해 주세요.

---

**Happy Coding! 🎉**
