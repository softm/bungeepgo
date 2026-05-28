# 태벗태권도 PGO 홍보 사이트

정적 HTML/CSS/JS만 사용하는 홍보 사이트입니다. 공개 페이지는 `index.html`, 파트너 전용 자료실은 `private/index.html`에 분리했습니다.

## 구조

- `index.html`: 공개 홍보 사이트
- `styles.css`: 공통 스타일
- `script.js`: 헤더 스크롤 처리
- `assets/`: 공개 이미지
- `private/`: PGO 지도 영상, 매뉴얼, PPT 등 비공개 자료실
- `private/.htaccess`: Apache용 IP 제한 예시
- `server/nginx-pgo-private.conf`: Nginx용 IP 제한 예시

## IP 제한 적용

HTML만으로는 특정 IP 접근 제한을 안전하게 구현할 수 없습니다. 실제 배포 서버에서 아래 중 하나를 적용해야 합니다.

Apache 서버라면 `private/.htaccess`의 `Require ip` 값을 실제 허용 IP로 바꿉니다.

Nginx 서버라면 `server/nginx-pgo-private.conf` 내용을 사이트 `server` 블록에 넣고 `allow` 값을 실제 허용 IP로 바꿉니다.

정확한 허용 IP는 본원, 사무실, 시범도장 네트워크에서 `내 공인 IP`로 확인한 값을 사용해야 합니다.

## 배포 전 연결할 값

- 상담 폼 전송처: 현재는 정적 안내만 표시합니다. 실제 접수는 폼 서비스, 카카오 채널, 문자 링크, 서버 API 중 하나로 연결해야 합니다.
- `private/content/`: 지도 영상, 안전 매뉴얼, 커리큘럼, PPT 파일을 업로드한 뒤 자료실 문구 또는 링크를 실제 파일명으로 바꾸면 됩니다.
