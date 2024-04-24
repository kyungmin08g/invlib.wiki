## 이벤트 핸들러 설정

인벤토리 열림(`InventoryOpenEvent`)과 닫힘(`InventoryCloseEvent`) 이벤트 제외하고 모든 이벤트는 취소됩니다. 예를 들어, 아이템을 클릭했을 때, 아이템은 잡히거나, 움직이거나, 버려지지 않습니다.

```java
InvLib invLib = InvLib.frame(lines, Component.text(title), () -> {
    onOpen(onOpenEvent -> {
        // 플레이어가 인벤토리를 오픈했을 때 실행할 코드..
    });

    list(item, onClickEvent -> {
        // 채워진 아이템을 클릭했을 때 실행할 코드..
    });

    slot(x, y, item, onClickEvent -> {
        // 해당 좌표에 있는 아이템을 클릭했을 때 실행할 코드..
    });

    onClickBottom(onClickEvent -> {
        // 플레이어가 보관함을 클릭했을 때 실행할 코드..
    });

    onClose(onCloseEvent -> {
        // 플레이어가 인벤토리를 닫았을 때 실행할 코드..
    });
});
InvLib.openFrame(player, invLib);
```


### list Function

```java
list(item, onClickEvent -> {
    // 채워진 아이템을 클릭했을 때 실행할 코드..
});
```

`list()`함수는 인벤토리의 모든 슬롯에 해당 아이템을 추가합니다.(보관함 제외) 위 코드에서 `item`대신 원하는 아이템을 넣으면되고 `onClickEvent`를 적용하고 싶지 않다면 `null`을 입력하면됩니다.