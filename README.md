# React Native 2026 Study

## 스터디 소개

1. React Native를 깊이 있게 학습하고 실제 프로젝트에 적용하며 성장하는 스터디입니다.
2. 꾸준한 실행과 협업을 통해 실무 역량과 문제 해결 능력을 함께 키워나가는 것을 목표로 합니다.
3. 매주 딥다이브 학습 또는 프로젝트 진행 내용을 공유하고 서로 피드백을 주고받습니다.

## 스터디 운영 규칙

1. 매주 **딥다이브 학습** 또는 **프로젝트 진행 내용** 중 최소 1개를 공유합니다.
2. 결과물의 규모와 관계없이 작은 진행 사항, 실패 경험, 막힌 부분도 공유합니다.
3. 공유 시 아래 3가지 항목을 반드시 포함합니다.
   - 이번 주 진행 내용
   - 어려웠던 점 또는 배운 점
   - 다음 주 목표
4. 피드백은 평가가 아닌 **함께 해결한다**는 관점으로 진행합니다.

## 스터디 마일스톤

**목표 기한: 2026.12.31**

> Expo를 사용하지 않고 React Native CLI를 기반으로 프로젝트를 진행합니다.<br/>
> 실무에서 필요한 프로젝트 초기 구축, 개발 환경 설정, 네이티브 설정 등을 직접 경험하며 개발 역량을 향상시키는 것을 목표로 합니다.

### 필수 진행 (기본)

- [ ] React Native CLI 프로젝트 세팅
- [ ] 프로젝트 아키텍처 및 구성
- [ ] 로그인 및 소셜 로그인
- [ ] 앱 아이콘 (App Icon)
- [ ] 스플래시 스크린 (Splash Screen)
- [ ] 테스트 앱 배포

### 선택 진행 (심화)

- [ ] QR 코드 연동 (QR Code Integration)
- [ ] 푸시 알림 (Push Notification Service)
- [ ] 생체 인증 (Biometric Authentication)
- [ ] 홈 화면 위젯 (Home Screen Widgets)
- [ ] 딥링크 및 유니버설 링크 (Deep Linking / Universal Links)
- [ ] 지도 연동 (Map Integration)
- [ ] 인앱 결제 (In-App Payments)
- [ ] CI/CD 파이프라인 (CI/CD Pipeline)

## 프로젝트 진행도

- [RN 프로젝트 진행도](https://app.notion.com/p/3cee63c6fa97802f82fee95ae1d77b36?pvs=21)

## 스터디 기록 일지

- [React Native 스터디](https://app.notion.com/p/2eae63c6fa978071851bd4b04e1a910e?pvs=21)

## 학습 자료

| 자료                                                                                                                 | 구분       |
| -------------------------------------------------------------------------------------------------------------------- | ---------- |
| [Core Components and APIs · React Native](https://reactnative.dev/docs/components-and-apis)                          | 공식 문서  |
| [React Native: Mobile App Development (CLI) 2026](https://www.udemy.com/course/react-native-mobile-app-development/) | Udemy 강의 |

## 개별 학습 노트

| 작성자 | 학습 주제                                                                                 |
| ------ | ----------------------------------------------------------------------------------------- |
| 럼블   | [PassKey 인증이란?](https://app.notion.com/p/3b5e63c6fa9780778f7fff39e42f3cf2?pvs=21)     |
| 우나   | [inunagram 개발 이야기](https://app.notion.com/p/3d85ced12d6f80d38825c5e83a89df2e?pvs=21) |

## 스터디 일지 사이트

Doxen으로 스터디 일지를 사이트에서 볼 수 있습니다.

```bash
npm ci
npm run docs:dev
```

`main` 브랜치에 변경 사항을 푸시하면 GitHub Actions가 사이트를 빌드하고 GitHub Pages에 배포합니다. 저장소의 **Settings → Pages → Build and deployment → Source**를 **GitHub Actions**로 설정해야 합니다. 배포 주소는 [스터디 일지 사이트](https://safience-una.github.io/rn-study/)입니다.
