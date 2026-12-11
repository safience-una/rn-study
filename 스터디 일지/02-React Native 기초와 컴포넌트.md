# React Native 기초와 컴포넌트

### 2주차 주제

**진행 날짜: 2026-02-06**

- Styling Bootcamp
- React & React Native Basic
- Basic Components
- Style Component Library (+a 추가 학습)
  - react-native-paper
  - react-native-page-indicator
  - ⭐️⭐️⭐️ react-native-reanimated
  - react-native-reanimated-carousel
  - rn-primitives(링크)

### 미아’s TIP!

- FlatList와 ScrollView
  - ScrollView는 모든 반응형 자식 컴포넌트를 한 번에 렌더링하지만, 이는 성능상의 단점이 있습니다.
  - 표시하려는 항목 목록이 매우 길다고 가정해 보세요. 여러 화면 분량의 콘텐츠일 수도 있습니다. 대부분 표시되지도 않을 수 있는 모든 항목에 대해 JS 컴포넌트와 네이티브 뷰를 한 번에 생성하면 렌더링 속도가 느려지고 메모리 사용량이 증가합니다.
  - 이때 FlatList가 유용합니다. FlatList는 항목이 화면에 나타나기 직전에만 렌더링 지연(lazy rendering)을 수행하며, 화면에서 완전히 벗어난 항목은 제거하여 메모리와 처리 시간을 절약합니다.
  - FlatList는 항목 간 분리선 표시, 다중 열 구성, 무한 스크롤 로딩 등 기본적으로 지원하는 다양한 기능을 구현할 때도 편리합니다.
- RN 왕초보의 흔한 실수 : ScrollView 내부에 FlatList를 중첩해서 사용하기
  - FlatList는 Scroll을 지원하기 때문에 중첩 사용 할 필요 없다
- Button vs Pressable vs Touchable~ 차이를 한번 공부해보세요!
- react native patch package
- Image
  - width
  - width, height 반드시 필요
  - width, height 둘 중 하나만 있으면 => aspectRatio 설정 필요
  - 이미지 리소스 크기를 미리 아는게 중요

### 럼블’s TIP!

- RN 에서 `<Text>` 컴포넌트를 AOS, iOS 에서 각각 다른 방식으로 네이티브 모듈을 사용해서 렌더링하는데, AOS의 경우에는 `<Text>`컴포넌트 내부에 문자열에 양 옆에 공백이 있으면 그대로 공백을 유지한 채 렌더링을 수행하지만, iOS에서는 양쪽의 공백에 대해 .trim() 을 사용하여 공백 텍스트를 없애고 렌더링합니다.
- patch-package 라이브러리를 사용하여 직접 라이브러리의 네이티브 코드나 JS단의 코드를 직접 수정하고(몽키패치) yarn install 할 시에 patch-package 코

### 소닉’s TIP!

- react-native-svg
- expo-image
  - expo-image vs react-native-fast-image

### 다음주 진행

- Getting Started on Social Media App
