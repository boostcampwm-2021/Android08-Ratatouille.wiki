![images](https://user-images.githubusercontent.com/56161518/144430411-8e723220-7ee6-40cd-b25d-6efba2477d60.jpg)

## Why?

타이머가 돌아가고 있으면, 사용자가 애플리케이션을 백그라운드로 전환했을 때도 사용자가 타이머의 시간을 볼 수 있도록 해야 하고, 타이머의 시간이 다되면 이 역시 사용자에게 완료되었다고 알려야 했습니다. 또한 애플리케이션이 백그라운드로 전환되었을 때 LMK로 인하여 프로세스가 죽게되는 상황을 방지해야 했습니다.

## How?

![Untitled](https://user-images.githubusercontent.com/56161518/144430443-93ea5c15-0b82-4f29-b4d6-040ea8513edb.png)

Android에서 기본적으로 제공되는 Notification을 이용하여 이를 구현하였습니다. ViewModel에서 타이머가 돌아가고 있으면 애플리케이션이 Background로 전환된 상태이면 타이머의 정보를 받아 Notification을 만들어 내게 했습니다.  또한 Foreground service에 애플리케이션을 등록하여 우선순위를 높이는 것으로 앱이  죽게 되는 상황을 방지하였습니다.

## Therefore
![number11](https://user-images.githubusercontent.com/56161518/144430413-8fee5fb0-f6c7-44f8-8b7f-258a4a82d5d0.gif)
![number12](https://user-images.githubusercontent.com/56161518/144430438-0d2fd087-4390-4392-a266-ee003cf5f808.gif)
![number13](https://user-images.githubusercontent.com/56161518/144430440-075ca8af-0f4a-440f-9240-7bc49a9ce9d3.gif)
