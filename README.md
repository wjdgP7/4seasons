# 4Seasons MVP v1

목표: **UI 확정 → 상품 DB 구조 검증 → 전복 1개 실제 상품 등록 → 인터넷에서 주문 테스트**를 한 번에 확인하는 모바일 우선 MVP.

## 현재 구현
- 모바일 쇼핑몰 UI
- 메인 → 상품목록 → 전복 상세 → 장바구니 → 주문/결제 → 주문완료 → 주문조회
- 관리자 상품 등록센터
- 전복 1개 기본 상품 DB 시드
- 상품 추가 등록 테스트
- localStorage 기반 주문/상품/장바구니 저장
- 실제 배포 가능한 정적 웹앱

## 중요한 제한
현재 결제는 **테스트 결제**이며 실제 카드 결제가 아닙니다. 운영 전환 때 서버 + Supabase + PortOne/Toss Payments를 연결해야 합니다.

## 배포
1. GitHub에 폴더 전체 업로드
2. Vercel에서 GitHub 저장소 Import
3. Framework preset은 Other 또는 Vite
4. Build command는 비워도 되며, 정적 파일이므로 Output Directory는 `/`가 아닌 루트로 제공되는 설정을 사용하거나 Vercel에서 Static으로 배포
5. 배포 후 모바일에서 URL 접속

가장 단순한 방법은 Vercel의 정적 사이트 배포 기능 또는 GitHub Pages를 사용하는 것입니다.

## 다음 개발
- Supabase Auth/DB/Storage
- 관리자 권한
- 공급자 관리
- 실제 이미지 업로드
- 실제 PG 테스트/승인/취소/환불
- 배송/송장
- 웹푸시
- 개인정보/약관/사업자 정보
