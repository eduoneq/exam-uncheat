# UNCHEAT Node v0.1 — 수신 전용 센서 노드 PCB

exam-uncheat 허브에 USB로 연결하는 **수신 전용(receive-only)** BLE / 2.4 GHz Wi-Fi 센서 보드입니다.
`firmware/esp32-sniffer` 펌웨어(ESP32-S3 빌드)를 그대로 올려 쓰도록 설계했습니다.

> **용도: 수신 전용.** 재밍·디오스(deauth)·패킷 주입용 회로나 부품은 없습니다.
> 단, ESP32-S3 모듈 자체는 일반 Wi-Fi/BLE 무선 칩이라 물리적으로 송신 능력이 있습니다. 수신 전용 동작은
> 이 저장소의 펌웨어(BLE observer + 수동 Wi-Fi 스캔, CI의 `no_tx_check`로 송신 코드 차단)가 보장하는 것이며,
> 하드웨어 차원에서 송신을 막은 보드는 아닙니다. 다른 펌웨어를 올리지 마세요.

이 보드는 **기본 기판(base board)** 입니다. 동박·실크에는 로고, 제품명, 버전, 슬로건을 넣지 않았고, 부품 번호·핀/커넥터/버튼/LED 표시·극성 마크만 있습니다. 브랜드 로고는 제작 파일에 들어 있지 않으며, 렌더 합성본만 `images/marketing/`에 있습니다.

| 앞면 | 뒷면 (기본 기판) |
| --- | --- |
| ![top](images/uncheat-node-top.png) | ![bottom](images/uncheat-node-bottom.png) |

![iso](images/uncheat-node-iso.png)

합성 렌더(참고용, 거버에 포함되지 않음):

| 뒷면 + 공식 로고 | 뒷면 이소메트릭 + 공식 로고 |
| --- | --- |
| ![bottom marketing](images/marketing/uncheat-node-bottom.png) | ![iso bottom marketing](images/marketing/uncheat-node-iso-bottom.png) |

## 주요 사양

| 항목 | 내용 |
| --- | --- |
| 크기 | 66 × 46 mm, 2층, 1.6 mm FR-4, M2.5 장착 홀 4개 |
| MCU | ESP32-S3-WROOM-1-**N16R8** (16 MB 플래시, 8 MB PSRAM). 안테나부는 보드 윗변 밖으로 돌출 배치 |
| USB | USB-C (USB 2.0 데이터 + 5 V 전원), ESP32-S3 내장 USB 직결 (USB-UART 칩 없음), CC 5.1 kΩ 풀다운, USBLC6-2SC6 ESD 보호 |
| 전원 | VBUS → SS14 → VSYS, 배터리 → AO3401A 부하 공유 → VSYS, AP2112K-3.3 LDO (600 mA) |
| 배터리 (선택) | 1셀 Li-ion/LiPo, JST-PH 2핀(B2B-PH-SM4-TBT), TP4056 충전 약 580 mA, 충전/완충 LED |
| 표시·입력 | PWR(녹), STATUS(청, IO4), ALERT(적, IO5) LED / RESET·BOOT·USER(IO7) 버튼 / 수동 부저 드라이버(IO6, 선택·DNP) |
| 확장 | nRF52840 확장 헤더 J3 (1×6, 2.54 mm): 3V3, GND, NRF_TX→ESP RX(IO18), NRF_RX←ESP TX(IO17), NRF_RST(IO15), NRF_IRQ(IO16) |
| 실크 | 부품 번호, 커넥터/버튼/LED 표시(PWR, STAT, ALERT, CHG, FULL, RST, BOOT, USER, nRF52840, BAT 1S), 극성 마크만 인쇄. 로고·제품명·버전·슬로건은 기판에 없음 |

## GPIO 할당

| 신호 | ESP32-S3 | 비고 |
| --- | --- | --- |
| USB D− / D+ | IO19 / IO20 (모듈 13·14번 핀) | 펌웨어 콘솔 `USB Serial/JTAG` 그대로 사용 |
| LED STATUS / ALERT | IO4 / IO5 | High = 켜짐 |
| 부저 | IO6 | NPN(MMBT3904) 구동, 수동 부저 |
| USER 버튼 | IO7 | 내부 풀업 사용, 누르면 Low |
| nRF UART | IO17(TX) / IO18(RX) | UART1 |
| nRF RST / IRQ | IO15 / IO16 | |
| BOOT / RESET | IO0 / EN | 다운로드 모드: BOOT 누른 채 RESET |

스트래핑 핀(IO0, IO3, IO45, IO46)은 BOOT 버튼 외에는 쓰지 않았습니다.

## 파일 구성

| 경로 | 내용 |
| --- | --- |
| `uncheat-node.kicad_pro / .kicad_sch / .kicad_pcb` | KiCad 9 프로젝트 (KiCad 기본 라이브러리만 사용) |
| `docs/uncheat-node-schematic.pdf` | 회로도 PDF |
| `docs/erc-report.txt`, `docs/drc-report.txt` | ERC/DRC 결과 |
| `fab/uncheat-node-gerbers.zip` | 거버 + 드릴 (JLCPCB/PCBWay 업로드용) |
| `fab/gerbers/` | 압축 전 거버·드릴·드릴맵 |
| `fab/uncheat-node-bom-jlcpcb.csv` | JLCPCB 조립용 BOM (Comment, Designator, Footprint, LCSC Part #) |
| `fab/uncheat-node-cpl-jlcpcb.csv` | JLCPCB 조립용 부품 좌표(CPL). 원점 = 보드 왼쪽 아래 |
| `fab/uncheat-node-bom-full.csv` | 전체 BOM (필수/선택 구분, DNP, LCSC 단가) |
| `fab/uncheat-node.step` | 3D STEP |
| `images/` | 기본 기판 3D 렌더, 레이아웃, 회로도 이미지 |
| `images/marketing/` | 공식 EDUONEQ 로고를 뒷면에 합성한 참고용 렌더 (제작 파일 아님) |

## 검증 상태

- **ERC: 오류 0, 경고 0**
- **DRC: 오류 0, 경고 0, 미연결 0, 회로도-PCB 불일치 0.** ESP32-S3 안테나부 실크와 USB-C 가장자리 실크는 보드 안쪽으로 정리했고, U3 레퍼런스 위치도 패드와 겹치지 않게 옮겼습니다.
- 설계 규칙: 최소 선폭·간격 0.15 mm, 비아 0.6/0.3 mm, 전원망 0.4 mm, 동박-외곽 0.3 mm (JLCPCB 2층 표준 공정 범위)
- 배선: 자동 배선 후 DRC로 확인했습니다. 앞·뒷면 GND 동박 채움 적용.
- **아직 실물 제작·측정은 하지 않았습니다.** 아래 "주문 전 확인"을 꼭 거쳐 주세요.

## JLCPCB 주문 방법

1. `fab/uncheat-node-gerbers.zip` 업로드 → 2층, 1.6 mm, 기본 옵션
2. **PCB Assembly** 켜기 → **Standard**, Top side. ESP32-S3 모듈은 X-ray 검사가 필요한 "Standard Only" 부품이라 Economic으로는 조립되지 않습니다.
3. BOM: `fab/uncheat-node-bom-jlcpcb.csv`, CPL: `fab/uncheat-node-cpl-jlcpcb.csv` 업로드
4. 부품 배치 미리보기에서 **회전 방향 확인** (특히 U1 모듈, J1 USB-C, U2/U3/U4, Q1/Q2, LED 극성). KiCad와 JLC의 기준 각도가 다른 부품은 화면에서 돌려 맞추면 됩니다.
5. J3 헤더와 BZ1 부저는 조립 제외(DNP)입니다. 받은 뒤 직접 납땜하세요.
6. 배터리 기능이 필요 없으면 U3, Q2, R4–R7, C6, C7, D6, D7, J2를 BOM에서 빼도 동작합니다(USB 전원 전용).

### 비용 추정 (JLCPCB 공개 요금 기준, **추정치**)

2026-11-18 기준 JLCPCB 공개 요금표와 LCSC 부품 단가로 계산했습니다. 아래 조립비는 Economic 요금으로 잡은 값이라, 실제로 주문해야 하는 Standard 조립은 셋업비와 스텐실 비용이 더 붙어 이보다 비쌉니다. 실제 견적은 업로드 후 화면 값이 기준입니다.

| 항목 | 5장 | 10장 |
| --- | --- | --- |
| PCB (2층, 66×46 mm) | $2.00 | $5.00 |
| 부품 (LCSC 단가, 최소수량 반영) | 약 $40.95 | 약 $67.60 |
| 조립비: 셋업 $8.18 + 스텐실 $1.53 + 확장부품 8종×$3.07 + ESP32 모듈 X-ray $1.64/장 + 납땜점 153개×$0.0016/장 | 약 $43.69 | 약 $53.12 |
| **소계 (배송·세금 제외)** | **약 $86.6** | **약 $125.7** |
| 배송비 | unknown (주문 화면에서 확인) | unknown |
| **소계 원화 환산** | **약 11.6만원 + 배송비** | **약 16.8만원 + 배송비** |

- 환율 1달러 = 1,338.2원 (2026-11-17 서울 외환시장 종가) 적용
- 확장(Extended) 부품: ESP32-S3-WROOM-1-N16R8(C2913202), TYPE-C-31-M-12(C165948), USBLC6-2SC6(C7519), AP2112K-3.3(C51118), TP4056(C16581), B2B-PH-SM4-TBT(C265003), 청색 LED(C84259), 1N4148W(C81598, 분류 확인 못 함 → 확장으로 계산)
- 부품 재고·가격은 수시로 바뀝니다. 주문 직전에 JLC 화면에서 재고 0인 부품이 없는지 확인하세요.
- 해외 직구 합계가 면세 한도를 넘으면 관부가세가 붙을 수 있습니다.

## 주문 전 확인 (중요)

1. **USB-C 위치**: 커넥터 앞면이 보드 아랫변에 맞춰져 있습니다. 케이스를 쓸 경우 개구부 위치를 확인하세요.
2. **안테나**: ESP32-S3 모듈 안테나부(약 6 mm)가 보드 윗변 밖으로 나옵니다(Espressif 권장 배치). 금속 케이스는 쓰지 마세요.
3. **배터리 극성**: JST-PH 배터리는 제조사마다 +/− 배선이 반대인 경우가 있습니다. 실크 `+` 표시와 배터리 선 색을 꼭 비교하세요.
4. **3D 렌더**: KiCad 기본 라이브러리에 일부 3D 모델이 없어 USB-C·택트 스위치·JST·SOIC는 비슷한 모델로 대체해 그렸습니다. 렌더는 참고용입니다.
5. 첫 제작은 5장으로 시작해 전원(3.3 V), USB 인식, 펌웨어 업로드, BLE/Wi-Fi 수신을 차례로 확인하세요.

## 라이선스

이 하드웨어 설계(`hardware/` 아래 KiCad 파일, 거버, BOM, 기본 기판 이미지)는 **CERN Open Hardware Licence Version 2 – Permissive (CERN-OHL-P-2.0)** 로 공개합니다. 전문은 [LICENSE-CERN-OHL-P-2.0.txt](LICENSE-CERN-OHL-P-2.0.txt)에 있습니다.
EDUONEQ 로고와 이름은 상표이며 라이선스에 포함되지 않습니다. 기본 기판의 동박·실크에는 로고를 넣지 않았습니다. `images/marketing/`의 합성 이미지는 참고용입니다.

---

### English summary

UNCHEAT Node v0.1 is a 66 × 46 mm, 2-layer, **receive-only** (by firmware) BLE / 2.4 GHz Wi-Fi sensor board for exam-uncheat. No jamming/deauth/injection hardware; the ESP32-S3 radio itself is TX-capable, so receive-only operation relies on the project firmware. ESP32-S3-WROOM-1-N16R8, native USB-C, AP2112K-3.3 LDO, optional TP4056 1S Li-ion charger with load sharing, status LEDs, buttons, optional buzzer and a 1×6 header for an nRF52840 board. Plain base board: no logo or product/version/slogan text on copper or silk. ERC 0, DRC 0 errors / 0 warnings / 0 unconnected. Gerbers, JLCPCB BOM/CPL and plain renders are in `fab/` and `images/`. Official-logo composites (not in fab files) are in `images/marketing/`. Not yet built or measured. Licensed CERN-OHL-P-2.0 (EDUONEQ logo excluded).
