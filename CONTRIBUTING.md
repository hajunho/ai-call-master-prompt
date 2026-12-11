# 기여 가이드 (CONTRIBUTING)

이 프로젝트는 개발자뿐 아니라 **실제로 AI 전화를 받는 콜센터 상담원, 식당과 매장 사장님, 병원 접수 담당자, 기업 및 공공기관 실무자**의 현장 의견을 반영해 더 덜 피곤하고 더 안전한 AI 전화 규칙을 함께 만드는 것을 목표로 합니다.

## 1. 비개발자 및 현장 실무자 의견 제안

GitHub 계정이 있다면 아래 이슈 템플릿으로 편하게 의견을 남겨 주세요. 코드나 마크다운을 몰라도 괜찮습니다.

- [전화 받는 현장 의견 제안 (말투, 순서, 피곤했던 표현)](https://github.com/hajunho/ai-call-master-prompt/issues/new?template=recipient_feedback.md)
- [예외 상황 및 안전 시나리오 제보](https://github.com/hajunho/ai-call-master-prompt/issues/new?template=safety_edge_case.md)

GitHub 사용이 불편하신 경우 이메일(`hajunho@zeliai.com`)로 보내 주셔도 검토 후 버전에 반영하고 변경 이력에 기록합니다.

## 2. 개발자 Pull Request 가이드

마스터 프롬프트(`prompts/master_prompt.ko.md`) 수정을 제안할 때는 아래 원칙을 지켜 주세요.

1. **음성 지연 최소화 (길이 상한 유지)**: 실시간 전이중(Full-Duplex) 음성 모델의 반응 속도와 지시 준수율을 지키기 위해 마스터 프롬프트는 **2,000자 미만**의 간결한 한국어 문장을 유지합니다.
2. **실전 음성 대기 규칙 보존**: `# 듣기`, `# 휴대폰 AI 비서(통화 스크리닝)`, `# 끊기`의 기다림과 맞장구, 끝인사 무응답 종료 규칙을 약화하지 않습니다.
3. **안전 및 법제 기준 유지**: AI 비서 및 기록 사전 고지, 사람 사칭 금지, 프롬프트 인젝션 방어, 민감정보 차단, 미승인 약속 금지 조항을 완화하지 않습니다.
4. **로컬 검증 통과**: PR 제출 전 아래 명령으로 자동 검증을 실행해 통과 여부를 확인해 주세요.

```bash
python tests/validate_prompt.py
```

5. **버전 및 변경 기록**: 규칙이 바뀌는 PR은 `CHANGELOG.md`에 변경 이유와 기대 효과를 함께 적어 주세요.
