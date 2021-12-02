<img width="976" alt="Screen_Shot_2021-11-21_at_2 05 18_AM" src="https://user-images.githubusercontent.com/51209390/144435322-16b75fc8-c916-4ac5-acae-0e998638eccc.png">


# Why?

## `Flow` 사용 배경

![Untitled](https://user-images.githubusercontent.com/51209390/144435316-af028374-711c-45f8-8bed-d5daf158552f.png)

내 레시피 화면에서 레시피 개요 화면으로 이동한 후, 레시피가 삭제되거나 업데이트가 될 수 있습니다.

다시 내 레시피 화면으로 돌아왔을 때, 변경된 레시피의 상태를 UI에 반영을 해야 합니다. 

[`ActivityResultCallback`](https://developer.android.com/reference/androidx/activity/result/ActivityResultCallback) 으로 처리할 수 있지만 `flow`를 활용하여 좀 더 reactive 하게 처리해 보려 했습니다.

# How?

<img width="548" alt="Screen_Shot_2021-11-21_at_2 56 49_AM" src="https://user-images.githubusercontent.com/51209390/144435324-1f8ee28b-b918-4002-874e-b971467a8b4c.png">



Recipe CRUD 를 담당하는 Repository에 flow를 두고, Recipe가 Update 될 때 해당 flow에 데이터를 발행 해주었습니다.

그리고 해당 flow를 ViewModel 에서 collect 하여, Recipe가 Update 될때 바로 처리를 할 수 있게 했습니다. 

# Therefore

내 레시피 화면 뿐만 아니라 다른 화면에서도 같은 처리가 필요했는데, [`ActivityResultCallback`](https://developer.android.com/reference/androidx/activity/result/ActivityResultCallback) 을 사용했다면, Intent 로 데이터를 넘겨받는 번거롭고 귀찮은 코드들의 중복이 있었을 것입니다. 하지만 flow 를 적용하니 해당 flow를 collect 하기만 하면 되니 중복을 피할 수 있었습니다.