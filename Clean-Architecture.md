
# 어쩌다 Clean Architecture?

어떤 아키텍처를 사용하느냐에 따라 프로젝트의 난이도가 바뀔 수 있기에, 프로젝트의 기획 단계에서 어떤 아키텍처를 사용할지 결정하기가 쉽지 않았습니다. 개발이 편리한 MVVM + Repository 패턴을 적용하여 간단하게 역할을 관리할지, 조금 복잡하지만 단계를 나누어 역할을 관리하는 클린 아키텍처를 사용할지 고민을 많이 했습니다.

다른 아키텍처 또는 아키텍처를 적용하지 않으면 프로젝트 초반에 쉬울지 몰라도, 프로젝트가 진행됨에 따라 점차 구조를 관리하기 어려워집니다. 이에 반해, 클린 아키텍처는 처음에 복잡하다고 느낄 수 있지만, 앞으로 개발이 진행되어도 초기의 복잡도에서 크게 향상되지 않습니다.

이 점 때문에, 저희는 프로젝트에 클린 아키텍처를 적용하기로 했습니다.

# Clean Architecture 적용기

![Untitled](https://user-images.githubusercontent.com/51209390/144430137-8b203778-abe1-4103-bd3d-19b4dc980d8c.png)

클린 아키텍처를 적용하기로 했지만, 이의 모든 요소를 적용하기에는 프로젝트의 규모가 작고 시간도 충분하지 않을 것으로 판단하여, 안드로이드에서 흔히 사용되는 클린 아키텍처 구조를 위의 이미지와 같이 조금 수정하여 프로젝트에 적용했습니다.

| Layer | Module | Role |
| --- | --- | --- |
| Application | app | Dependency Injection |
| Presentation | presentation | View, ViewModel |
| Domain | domain (Kotlin Library) | Model, UseCase, Repository Interface |
| Data | data (Kotlin Library) | Repository Implementation, Data Source Interface |
| Data Source | local, remote | Data Source Implementation, DAO, Room/Firebase |

클린 아키텍처를 적용하면서, `presentation`, `domain`, `data`, `local`, `remote` 5개의 module이 추가되었습니다. 이 중 `domain`과 `data` module은 Android Components를 사용할 필요가 없어서 Kotlin Library로 추가되었습니다.

개발 과정에서는 Domain과 각 interface를 먼저 정의하고 `Data Source` - `Repository` - `UseCase` - `Presentation`의 순서로 작업을 진행하는 전략으로 각자 자기가 개발 중인 layer에 집중할 수 있도록 계획했습니다.

# 그래서 저희가 느낀 클린 아키텍처는요..

![Untitled 1](https://user-images.githubusercontent.com/51209390/144430317-82a2fc77-ae43-4748-a4e3-53626536094b.png)

라따뚜이`s 클린아키텍처 요약도

저희 프로젝트 구조의 요약된 형태입니다. 

가장 중요한 비즈니스룰을 담고있는 도메인 레이어를 중심으로
저희가 클린 아키텍처를 구현하면서 느꼈던 장점에 대해 설명해보겠습니다.

![Untitled 2](https://user-images.githubusercontent.com/51209390/144430544-10c1bd2b-bb3f-4bc7-8e39-a30f379e1377.png)

`UseCase`는 사용자의 입력과 그에 대응하는 출력 그리고 그 출력을 생성하기 위한 처리 단계를 기술합니다.
즉 비즈니스 룰을 어떻게 처리할지 설명하고 있는 것이 `UseCase` 라 볼 수 있습니다.

<img width="509" alt="Screen_Shot_2021-12-02_at_8 15 47_PM" src="https://user-images.githubusercontent.com/51209390/144430393-a8ad4fc7-c008-4bcd-802f-8c95541d6cd8.png">

레시피 추가하기와 레시피 수정하기 `UseCase` 입니다.
개발 초기에 다음 두 `UseCase`가 처리하는 내용은 보시는 바와 같이 서로 같았습니다.
수정에서 덮어쓰기 정책을 사용했기때문에 이 두 `UseCase`가 처리하는 내용이 같아지게 되었습니다.


<img width="509" alt="Screen_Shot_2021-12-02_at_8 17 32_PM" src="https://user-images.githubusercontent.com/51209390/144430689-e0bf89a4-868c-4b3a-b7da-cf1b8d8a3b51.png">



그래서 코드 중복을 줄이고자 레시피 저장하기라는 `UseCase` 하나로 합쳐서 사용하기로 했습니다.

<img width="509" alt="Screen_Shot_2021-12-02_at_8 18 36_PM" src="https://user-images.githubusercontent.com/51209390/144430782-9a73787d-6373-4b5e-afc6-0da60fc219b1.png">

그러다가 레시피를 새로 추가할때는 레시피 id를 생성 해야 하는 것으로 `비즈니스 룰`이 변경 되었습니다.
그런데 레시피 수정할때도 이 `UseCase`가 사용된다는 것을 망각하고 항상 레시피 ID를 생성하게끔  코드를 작성해버렸습니다.
이 코드는 그대로 배포되어 레시피 수정할때 덮어쓰지 못하고 새 레시피가 생성되는 버그를 유발하게 되었습니다.

<img width="509" alt="Screen_Shot_2021-12-02_at_8 21 00_PM" src="https://user-images.githubusercontent.com/51209390/144430794-7a29abe4-fc07-4b64-ab45-5f95769a39f8.png">

즉, `SRP(단일 책임 원칙)` 를 위배하여  우발적 중복 문제에 부딪히게 된 것인데요,
레시피 추가히기와 레시피 수정하기는 서로 다른 이유로 변경이 일어날 수 있는 독립적인 기능입니다.
하지만 이 두 독립적인 행위가 하나의 `UseCase`를 사용하도록 해버렸고
레시피 추가하기 에서의 변경의 여파가 레시피 수정하기에 그대로 전해져버린 것입니다.

<img width="509" alt="Screen_Shot_2021-12-02_at_8 22 11_PM" src="https://user-images.githubusercontent.com/51209390/144430819-63f5d9ea-bf22-4f35-92db-96ce82e0af58.png">

따라서 저희는 위와 같이 두 클래스를 나누었습니다.

<img width="509" alt="Screen_Shot_2021-12-02_at_8 22 29_PM" src="https://user-images.githubusercontent.com/51209390/144430832-e676b7ce-c75a-4754-8470-599146f6b2c7.png">

우리는 모든 `UseCase`가  하나의 책임 갖도록 , 즉 변경의 이유가 하나뿐이도록  `UseCase` 를 잘게 쪼갰습니다.

클린 아키텍처에서는 이런  `SRP(단일 책임 원칙)`을 강조하고 있습니다. 
이 원칙을 준수하면 위에 나온 우발적 중복 문제에서 벗어날 수 있고
기능이 추가될 때는 기존 클래스의 수정 없이 추가만 일어나므로 `OCP(개방 폐쇠 원칙)`을 준수하기 수월해 집니다.
따라서 변경에 유연한 아키텍처 설계가 가능해집니다.
아 참, `개방 폐쇠 원칙`을  준수하기 위해  지켜야 하는 원칙이 또 하나 있습니다.
바로 `DIP(의존성 역전 원칙)`입니다.

<img width="509" alt="Screen_Shot_2021-12-02_at_8 26 01_PM" src="https://user-images.githubusercontent.com/51209390/144430855-93fc51be-2c77-40fb-bbd1-3e522d71527b.png">


비즈니스 룰이 외부 환경 (UI, DB)  에 의존하게 되면 외부 환경의 변경의 여파가 그대로 비즈니스 룰에 전파됩니다.
하지만 비즈니스룰은 이러한 외부 환경과 독립적이어야 합니다.
비즈니스룰은 DB가 무엇인지, UI 가 어떤지 에 따라 달라져서는 안 되기 때문입니다.
따라서 비즈니스룰은 외부 환경의 변화에 보호받아야 합니다. 

<img width="509" alt="Screen_Shot_2021-12-02_at_8 26 40_PM" src="https://user-images.githubusercontent.com/51209390/144430895-0f329e1c-5017-41d0-852f-f8fe70b260d3.png">

 `의존성 역전`을 시키면 외부 환경이 비즈니스 룰에 의존하도록 할 수 있습니다.
이렇게 하면 장점이 무엇일까요?

<img width="575" alt="Screen_Shot_2021-12-02_at_8 28 11_PM" src="https://user-images.githubusercontent.com/51209390/144430907-483f6d5c-26b1-4b92-8be7-2ad6a4c3d530.png">

우리는 개발 초기에 각 레이어를 한 사람씩 맡아 따로 개발해보았습니다.
우선 필수적인 도메인 레이어 구현은 해놓고,
나머지는 완전히 독립적으로 따로 개발을 진행했습니다.

프레젠테이션 레이어 개발을 맡은 사람의 입장에서 보면 ,
Viewmodel에서 `UseCase` 를 통해 데이터를 가져오려면, 어쨌든 Repository 구현체가 필요합니다.
그래서 FakeRepositoryImpl 을 만들어 두고 사용했습니다.

<img width="575" alt="Screen_Shot_2021-12-02_at_8 28 28_PM" src="https://user-images.githubusercontent.com/51209390/144430932-39a087a9-5907-4104-b606-f93652b51d8f.png">

그러다 Data Layer 구현이 끝나면, FakeRepositoryImpl을 RepositoryImpl로 갈아끼우기만 하면 다른 수정은 필요 없이 정상적으로 동작하게 됩니다. 

저희는 여기서 **각 레이어 구현의 세부사항은 다른 레이어에 일절 영향을 미치지 않음**을 확인했습니다.
클린 아키텍처에서 설명하는 변화에 유연한 구조란 이런 것이구나 라는 것을 느꼈습니다.

각 레이어의 `관심사 분리`가 이루어지고 중요한 도메인 모듈을 제외한 외부 모듈들은 도메인 레이어에 대한 플러그인이 되었습니다. 이로 인해 각 모듈을 독립적으로 개발 및 배포 할 수 있겠다고 생각했습니다.

![Untitled 1](https://user-images.githubusercontent.com/51209390/144430981-2e6a5bca-8a56-4d3f-bbc2-16c95cd1fb68.png)

라따뚜이`s 클린아키텍처 요약도

정리 하자면,
저희가 느낀 클린 아키텍처는 `SOLID 원칙`을 준수하여
아키텍처를 변화에 최대한 `유연`하게 만듬으로써
기능 추가 및 유지 보수에 드는 `개발 비용을 최소`화 할 수 있는 아키텍처였습니다.

클린 아키텍처에 대해 완벽히 이해하진 못했지만
유연한 아키텍처가 갖는 의미가 무엇인지 알게되었고
그런 아키텍처를 설계하기 위해 필요한 기법들에 대해 조금이나마 알 수 있었습니다.