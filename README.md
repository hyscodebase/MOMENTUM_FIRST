# 서울 버스 정류장·노선 분석

서울 버스 데이터를 정리하고 정류장별 노선 수와 승하차 현황을 시각화하는 분석 노트북 모음입니다. 노트북과 그래프 이미지는 포함되어 있고 원본 CSV는 별도로 준비해야 합니다.

## 자료

| 파일 | 내용 |
|---|---|
| [last_momentom.ipynb](last_momentom.ipynb) | CSV 점검·정류장명 정규화·노선 수 집계와 그래프 |
| [whyno.ipynb](whyno.ipynb) | CSV 인코딩 처리·한글 폰트·상위 정류장 시각화 |
| [승하차 프로젝트 노트북](%E1%84%91%E1%85%B3%E1%84%85%E1%85%A9%E1%84%8C%E1%85%A6%E1%86%A8%E1%84%90%E1%85%B3_4%E1%84%87%E1%85%A5%E1%86%AB_%28%E1%84%8B%E1%85%B5%E1%84%8C%E1%85%B5%E1%84%8B%E1%85%B3%E1%86%AB%29_%28%E1%84%80%E1%85%B3%E1%84%85%E1%85%A2%E1%84%91%E1%85%B3_top3%2C_%E1%84%89%E1%85%A2%E1%86%A8%2C_%E1%84%8C%E1%85%A5%E1%86%BC%E1%84%85%E1%85%B2%E1%84%8C%E1%85%A1%E1%86%BC%E1%84%86%E1%85%A7%E1%86%BC_%E1%84%89%E1%85%AE%E1%84%8C%E1%85%A5%E1%86%BC%29.ipynb) | 월별 버스 승하차 자료 결합과 상위 정류장 그래프 |
| [top10_stops.png](top10_stops.png%29 · [top10_lines.png]%28top10_lines.png) | 저장된 분석 그림 |

## 실행

Python 3와 독립된 가상환경에서 시작합니다. 저장소 루트에서 실행하세요.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install jupyterlab pandas numpy matplotlib seaborn openpyxl
jupyter lab
```

Windows에서는 가상환경 활성화 명령을 `.venv\Scripts\activate`로 바꿉니다.

## 입력 파일

노트북에 따라 다음 파일이 필요합니다.

- `merged_2025_bus_data.csv`
- `merged_BUS_STATION_2025.csv`
- `BUS_STATION_BOARDING_MONTH_202507.csv` ~ `BUS_STATION_BOARDING_MONTH_202510.csv`

`base_dir`, `CSV_PATH`, 개별 파일 목록을 실제 위치에 맞춰 변경하세요. 일부 셀에는 작성자의 데스크탑·Colab 경로가 남아 있습니다.

## 실습 참고

한글 컬럼의 인코딩은 UTF-8·CP949 등을 확인하고 그래프에는 한글 폰트를 지정합니다. 노트북에는 수정 전후의 시도와 중복 셀이 함께 있어, 모든 셀을 무조건 일괄 실행하기보다 최종 분석 셀을 확인해 진행하세요. 과거 pandas 인자(`error_bad_lines` 등)를 사용한 셀은 설치한 버전에 맞게 수정이 필요할 수 있습니다.
