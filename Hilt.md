![https://blog.kakaocdn.net/dn/bY13zP/btqFt4Xhh9L/XnXciCYibWiTSG23UIq9X1/img.png](https://blog.kakaocdn.net/dn/bY13zP/btqFt4Xhh9L/XnXciCYibWiTSG23UIq9X1/img.png)

## 왜 Hilt를 사용했는가?

저희 앱은 Clean Architecture + 객체 지향적 설계 + MVVM + Repository 패턴을 이용하고 있습니다.

이때 `SOLID`의 `의존관계 역전 원칙`에 따라 DataSource와 Repository를 사용하는 측에서 생성하는 것이 아닌, 생성된 객체를 외부에서 주입받아야 하는데, 안드로이드는 특히 Activity와 Fragment의 생명주기를 시스템에서 관리하고 있어 객체를 주입받는 것이 쉽지 않습니다.

이 프로젝트에서는 이러한 문제를 해결하기 위해 의존성 주입 라이브러리를 이용하게 되었습니다.

안드로이드에서의 의존성 주입 라이브러리는 `Koin`, `Dagger`, `Hilt` 등이 있습니다.

`Koin`은 런타임에서 의존성이 주입되므로 컴파일 시 의존성 주입을 하는 `Dagger`나 `Hilt` 보다 런타임시 오버헤드가 발생하게 되어 앱의 성능이 저하되는데, 이로 인해 이 프로젝트에서는 배제하게 되었습니다.

`Dagger` 와 `Hilt`중에서 저희는 작성해야 하는 코드의 양이 비교적 적으면서도 `Dagger`에 대한 학습을 함께 할 수 있는 `Hilt`를 사용하기로 했습니다.

## 어떻게 사용했는가?

이 프로젝트는 multi modules의 Clean Architecture로 구성되어 있습니다. 이 중 `domain`과 `data` 모듈이 Kotlin Library로 구성되어 있어 Hilt를 사용할 수 없게 되었고, 두 개의 모듈에서만 `Hilt`가 아닌 `Dagger`를 사용하였고, 어플에 의존성을 바로 제공하는 다른 모듈과는 다르게 `app`모듈을 한 번 더 거쳐 어플 전체에 의존성을 제공했습니다.

![Untitled](https://user-images.githubusercontent.com/51209390/144432015-4916e7d2-7470-4ccd-92ab-dcf11ebb08fb.png)


기본적으로 Repository, DataSource, UseCase 등의 구현체는 `constructor injection`을 선언하여 의존성을 제공하였고, `Firebase`, `Room` 등의 라이브러리와 interface에 대한 의존성은 각 layer의 module 하위에 의존성을 제공하는 Dagger Module을 두어 `Provides`와 `Binds`를 통해 의존성을 제공하도록 했습니다.

## Hilt는 어땠는가?

라이브러리를 사용하지 않을 때는 객체의 생성부터 주입되는 과정을 일일이 작성해주어야 했는데, Hilt에서는 `@Inject` 어노테이션으로 의존성 주입할 수 있게 되어 의존성 제공을 위한 반복되는 코드가 많이 줄어들었습니다.

또한, Singleton으로 객체를 생성할지 여부도 어노테이션으로 관리할 수 있게 되었고, 이를 통해 Room, Firebase API, 그리고 data layer의 객체들을 별도의 조치 없이 singleton으로 사