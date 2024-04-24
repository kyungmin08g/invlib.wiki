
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