# Paging

Created: 2021년 12월 2일 오후 7:59
|Local|Remote|
|----|----|
|![my_paging](https://user-images.githubusercontent.com/56161518/144429845-dc1bdcf9-bfc1-4593-b723-6a07664c44b6.gif)|![other_paging](https://user-images.githubusercontent.com/56161518/144429876-38a50da1-da17-4c9b-8f72-58196da740b7.gif)|




## DB 처리

레시피 데이터 여러개를 로드 해야할때 한 번에 다가져오지 않고 10개씩 가져오도록 페이징 처리를 했습니다.

```kotlin
@Query("SELECT * FROM RecipeMeta ORDER BY createTime DESC LIMIT :pageSize OFFSET :index")
```

Room 의 경우, Query에 limit 와 offset 키워드를 이용하여 원하는 개수만큼 가져올 수 있도록 쉽게 구현이 가능했습니다.

하지만 Firestore 의 경우, offset 키워드를 지원하지 않아서 다른 방법을 찾아야 했습니다.

```kotlin
firestore.collection("Recipe")
	.orderBy("viewCount")
	.startAfter(1)
	.limit(2)
	.get()
```

처음에 `startAfter` 라는 함수를 이용해서
컬럼A로 정렬하고 A값이 X 초과/미만인 값을 N개 가져오는 식으로 구현하였는데요,
다음과 같은 문제가 있었습니다.
Page size 가 10이고 컬럼 A에 10이 15개가 있으면
첫 페이지 에서 컬럼 A 가 10인 record를 10개 가져오는데. 두번째 페이지에서는 11 부터 가져오게 됩니다.

문제를 해결하기 위해 공식문서를 좀 더 찾아보았는데요,
startAfter 에 Document 스냅샷이라는 것을 넣어 주는 방법이 있었습니다.
그래서 데이터베이스 스냅샷 개념에 대해 학습하고
이를 적용하여 문제를 해결할 수 있었습니다.

```kotlin
firestore.collection("Recipe")
	.orderBy("viewCount")
	.startAfter(snapshot)
	.limit(2)
	.get()
```

## RecyclerView 처리

```kotlin
recyclerViewOthersRecipe.addOnScrollListener(object : RecyclerView.OnScrollListener() {

    override fun onScrolled(recyclerView: RecyclerView, dx: Int, dy: Int) {
        super.onScrolled(recyclerView, dx, dy)

        recyclerViewOthersRecipe.adapter?.let { adapter ->
            val lastVisibleItemPosition =
                (recyclerViewOthersRecipe.layoutManager as LinearLayoutManager).findLastCompletelyVisibleItemPosition()
            val lastItemPosition = adapter.itemCount - 1
            if (lastVisibleItemPosition == lastItemPosition && adapter.itemCount != 0 && dy > 0) {
                this@OthersRecipeFragment.viewModel.fetchNextRecipeListPage(false)
            }
        }
    }
})
```

LinearLayoutManager 의 findLastCompletelyVisibleItemPosition 이용했습니다.

화면에서 완전하게 보이는 마지막 아이템이 리사이클러 뷰의 마지막 아이템이면, 

다음 페이지를 가져오도록 구현했습니다.