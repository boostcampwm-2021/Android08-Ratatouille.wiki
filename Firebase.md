Created: 2021년 11월 20일 오후 10:45


![1_eijLU1VugXWBRQvopPKyEg](https://user-images.githubusercontent.com/51209390/144433324-e5f904ea-84b8-4158-9ce0-429f4725af06.png)

## Firebase를 선택한 이유

기획 단계에서, 사용자들의 데이터(레시피)를 공유하기 위해서는 백엔드가 필요했고, 레시피 종류와 같이 추후에 추가되거나 변경될 가능성이 높은 데이터 역시 서버에서 제공해 주기로 했습니다.

백엔드를 직접 구현하는 방법도 고려했지만, 주어진 기간 내에 서버를 포함한 모든 기능을 구현하기에는 다소 촉박하다고 느꼈습니다. 그래서 저희는 앱 개발에 더 집중하고자 Firebase를 통해 백엔드를 구축하기로 했습니다.

## Firebase를 어떻게 사용했나

이 프로젝트에서는 Firebase의 여러 기능 중 Firestore와 Firebase Storage를 사용하여 데이터의 업데이트와 공유를 구현했습니다.

### Firestore

사용자가 레시피를 추가할 때 레시피 종류를 선택하게 되는데, 상황에 따라 사람들이 관심을 보이는 음식 종류가 바뀔 수 있고, 별도로 분리하지 않았던 종류가 커지는 상황을 대비하여 종류와 순서를 벡엔드에서 관리하기로 했습니다.

이를 위해, Firestore에 기획된 순서대로 데이터를 미리 정의하고, 사용자가 종류를 선택할 때마다 백엔드에서 업데이트된 레시피 종류를 받아와 화면에 표시할 수 있도록 했습니다.


![Untitled](https://user-images.githubusercontent.com/51209390/144433400-bdaae4e7-6a2a-4080-b25a-c3e36d0f4683.png)

![Untitled 1](https://user-images.githubusercontent.com/51209390/144433410-2df9efb1-baa9-4d2c-873f-70b5b0cfd26b.png)



힐끔보기 화면에서 다른 사용자가 업로드한 레시피를 볼 수 있는데, 이 역시 Firestore에 레시피를 저장하여 구현했습니다.

네트워크에 있는 레시피를 한 번에 너무 많이 로드하면 불필요한 리소스를 사용하게 되어, 라이브러리로 제공되는 정렬과 스냅샷 기능을 통해 Firestore에 있는 레시피를 paging하여 조금씩 로드되도록 했습니다.

![number7](https://user-images.githubusercontent.com/51209390/144433423-ff6ed1f8-a9bf-4396-9ba7-651c0565ddfe.gif)

### Firebase Storage

새로운 레시피를 추가하거나 수정할때 해당 레시피에 대한 이미지를 추가할 수 있습니다. 이미지를 Firestore에 업로드하여 관리하는 것은 비효율적이라고 판단하여, 이미지는 Firebase Storage에 분리하여 저장했습니다.

사진을 포함한 레시피가 업로드될 때, Firebase Storage에 이미지가 먼저 업로드되고, 해당 이미지의 경로가 레시피 데이터에 포함되어 Firestore에 함께 저장됩니다.

![Untitled 2](https://user-images.githubusercontent.com/51209390/144433438-399c0814-7293-46bd-bd7a-bdd8785a595f.png)

## 그리하여~

Firebase를 사용함으로써 별도의 백엔드를 구축하지 않고도, 사용자 간의 레시피 공유를 쉽게 구현할 수 있었고, 레시피 종류가 추가/수정되거나 순서가 변경될 때마다 앱을 재배포하지 않고도 바로 적용될 수 있도록 했습니다.

NoSQL 방식을 사용하는 Firestore 덕분에, Room에서의 구현과는 다르게, 백엔드에서 레시피와 레시피 단계 사이의 관계를 복잡하게 정의하지 않아도 그 관계를 명확히 할 