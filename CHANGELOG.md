# BlinkDesk Release Notes

## v1.0.1 (Build 10002) — 2026-12-18

- **원격 제어**: DXGI Desktop Duplication + D3D11 저지연 화면 캡처 및 렌더링, 다중 모니터 음수 원점/혼합 DPI 좌표 매핑, WASAPI Loopback 오디오(기본 꺼짐)
- **보안 및 승인**: 12자리 기기 번호, OS CNG/TPM ECDSA-P256 장치 키, 현장 세분화 권한 승인(기본 화면 보기 전용, 60초 만료), 긴급 종료 단축키(`Ctrl+Alt+End`)
- **원격 파일 관리**: 허용 루트 한정 양쪽 탐색, 16 KiB 청크 및 1 MiB 체크포인트, SHA-256 검증 후 원자적 교체, 심볼릭 링크/정션 이탈 차단, 삭제 전 File ID 대조
- **배포 보호**: 핵심 .NET 4.8 모듈 전체 ConfuserEx 난독화/암호화 적용, TUF 스타일 ECDSA-P256 서명 업데이트 및 롤백 보호