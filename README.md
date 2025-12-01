# Etherscan API 데이터 분석 예제

Etherscan API를 활용한 이더리움 블록체인 데이터 수집 및 분석 예제 프로젝트입니다.

## 📋 프로젝트 소개

이 프로젝트는 Etherscan API를 사용하여 다음과 같은 분석을 수행합니다:

- 최신 블록 번호 조회
- 특정 주소의 ETH 잔액 조회
- 트랜잭션 내역 조회
- ERC-20 토큰 Transfer 이벤트 분석
- Whale(고래) 활동 추적
- (추가 예정) 네트워크 분석 기능
- (추가 예정) NetworkX 기반 거래 시각화

## 🚀 시작하기

### 필요 사항

- Python 3.7 이상
- Etherscan API Key ([여기서 발급](https://etherscan.io/apis))

### 설치

1. 저장소 클론
```bash
git clone https://github.com/LSH1218/etherscan-analysis.git
cd etherscan-analysis
```

2. 필요한 패키지 설치
```bash
pip install -r requirements.txt
```

3. 환경 변수 설정

`.env` 파일을 생성하고 Etherscan API 키를 설정하세요:
```
ETHERSCAN_API_KEY=your_api_key_here
```

⚠️ **중요**: `.env` 파일은 절대 깃허브에 업로드하지 마세요!

## 📊 주요 기능

### 1. 기본 블록체인 데이터 조회
- 최신 블록 번호 확인
- 주소별 ETH 잔액 조회
- 트랜잭션 히스토리 조회

### 2. ERC-20 토큰 분석
- Transfer 이벤트 로그 수집
- 토큰 플로우 데이터셋 생성
- pandas DataFrame으로 변환

### 3. Whale Activity 분석
- 대규모 거래(10k, 100k 이상) 필터링
- 시간대별 고래 활동 추이 분석
- 주요 송금/수신 주소 분석

### 4. (추가예정) 네트워크 분석
- NetworkX를 활용한 거래 네트워크 시각화
- 거래소 주소 자동 추정 (degree, betweenness 기반)

## 📁 파일 구조

```
.
├── README.md
├── requirements.txt
├── .env.example
└── etherscan_analysis.ipynb    # 메인 분석 노트북
```

## 🔍 사용 예제

### 기본 사용법

```python
import requests
import os
from dotenv import load_dotenv

# 환경 변수 로드
load_dotenv()
API_KEY = os.getenv('ETHERSCAN_API_KEY')

# 최신 블록 조회
CHAIN_ID = 1  # Ethereum Mainnet
url = f"https://api.etherscan.io/v2/api?chainid={CHAIN_ID}&module=proxy&action=eth_blockNumber&apikey={API_KEY}"
response = requests.get(url).json()
print(response)
```

자세한 사용 예제는 `etherscan_analysis.ipynb` 노트북을 참고하세요.

## 📈 분석 결과 예시

- Whale(고래) 거래 탐지
- (추가 예정) Whale(고래) 거래 시각화
- 시간대별 거래량 추이
- 주요 송금/수신 주소 랭킹
- (추가 예정) 네트워크 그래프를 통한 거래 패턴 분석

## ⚠️ 주의사항

1. **API Rate Limit**: Etherscan API는 무료 플랜 기준 초당 5회 요청 제한이 있습니다.
2. **API Key 보안**: API 키는 절대 코드에 직접 작성하지 말고 환경 변수를 사용하세요.
3. **데이터 범위**: 대량의 데이터를 조회할 때는 청크(chunk) 단위로 나눠서 요청하세요.

## 🛠️ 기술 스택

- **Python 3.x**
- **pandas**: 데이터 분석
- **matplotlib**: 데이터 시각화
- **web3.py**: 이더리움 데이터 파싱
- **networkx**: (추가 예정) 네트워크 그래프 분석
- **requests**: HTTP API 요청

## 📝 라이선스

이 프로젝트는 MIT 라이선스 하에 배포됩니다.

## 🤝 기여하기

버그 리포트, 기능 제안, Pull Request 모두 환영합니다!

## 📧 연락처

질문이나 제안사항이 있으시면 이슈를 등록해주세요.

---

⭐ 이 프로젝트가 도움이 되었다면 스타를 눌러주세요!
