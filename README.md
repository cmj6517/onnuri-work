# ONNURI WORK
청년 일경험 통합관리 프론트엔드 데모.

## Vercel 배포
1. GitHub에서 Private 저장소 onnuri-work 생성.
2. 이 폴더의 파일을 저장소 루트에 업로드하고 커밋.
3. https://vercel.com/new 에서 GitHub 저장소 Import.
4. Framework Preset: Other. Root Directory: 저장소 루트. Build Command: 없음. Output Directory: .
5. Deploy.

별도 패키지 설치나 환경변수 없이 실행됩니다. index.html을 브라우저에서 직접 열어도 됩니다.

## 제한
가상 데이터 전용입니다. 역할 전환은 인증이 아니며 기업 대표 화면은 첫 번째 가상 기업으로 제한하는 UI 시뮬레이션입니다. 실제 개인정보나 서류를 입력하지 마세요. 실제 운영에는 서버 인증, Supabase RLS, 비공개 파일 저장소, 감사 로그, 권한 검증이 필요합니다.
