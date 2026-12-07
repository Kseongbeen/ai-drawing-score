# AI 선생님 그림 채점

스케치북에 그린 그림을 웹캠(또는 휴대폰 사진)으로 보여 주면, AI가 제시어와 얼마나 비슷한지 점수를 매겨 주는 웹 페이지입니다. 모든 계산은 브라우저 안에서 이루어지며 사진은 어디에도 전송·저장되지 않습니다.

- 사용: 페이지를 열고 카메라 권한 허용 → 제시어를 스케치북에 그리기 → 노란 칸에 비추고 Space(또는 채점 버튼)
- 휴대폰: "📷 사진 찍어 채점" 버튼으로 찍어도 됩니다.
- 키: Space 채점 / N 다음 제시어 / L 실시간 추측 / H 예시 그림 / M 좌우 반전 / 1~5 조 점수 추가

## 출처
- 인식 모델: [DoodleNet](https://github.com/ml5js/ml5-data-and-models) (ml5.js, MIT License), Quick, Draw! 데이터 345개 단어로 학습
- 예시 그림: [Google Quick, Draw! Dataset](https://github.com/googlecreativelab/quickdraw-dataset) (CC BY 4.0)
- [TensorFlow.js](https://github.com/tensorflow/tfjs) 4.22.0 (Apache License 2.0)
