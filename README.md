# 나만의 귀여운 바다 (sea-drawing)

원작자 허락을 받아 원본(263dsea)을 그대로 옮긴 복사본입니다. 바뀐 점은 세 가지뿐이에요.
- Firebase를 우리 프로젝트(face-tree)로 바꿨어요. 저장 위치: `seadraw/{방이름}/fish`
- 오른쪽 아래에 "© FlowDX · ai@flowdx.kr" 표시를 넣었어요.
- 배경 영상은 같은 폴더의 `sea.mp4`를 써요.

## 쓰는 법
- 주소 뒤에 `?room=edu02`처럼 붙이면 방이 나뉘어요. 큰 화면의 QR도 그 방 주소로 만들어져요.
- 흰 배경 그림을 올리면 배경이 투명해지고, 50초 동안 바다를 헤엄친 뒤 사라져요.

## Firebase 규칙
`database.rules.json`는 face-tree 전체 규칙(다른 앱 포함)이에요. Firebase 콘솔 규칙 탭에 통째로 붙여 넣고 게시하세요.
