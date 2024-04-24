## 인벤토리 만들기

InvLib로 인벤토리 만드는 방법은 다음과 같습니다.

```java
InvLib invLib = InvLib.frame(lines, Component.text(title), init);
```
위 코드의 `lines` 대신에 원하는 인벤토리의 세로줄의 개수를 넣으세요. 모든 가로줄의 개수는 9입니다. 그리고 `title` 대신에 원하는 인벤토리의 이름을 넣으세요.


## 아이템 설정

InvLib에서 좌표 표기 방식은 일반적인 좌표평면과 같습니다. 왼쪽 아래에서 오른쪽으로 갈수록 x좌표값은 증가하고, 위로 갈수록 y좌표값이 증가합니다.

<img width="1202" alt="InvLib-Inventory" src="https://github.com/kyungmin08g/invlib/assets/150446712/31c856fc-6149-4b27-9e0c-db356aa3c68a">

```java
InvLib invLib = InvLib.frame(lines, Component.text(title), () -> {
    slot(x, y, item, onClickEvent);
});
```

* `x`에 해당 x좌표 넣고, `y`에 해당 y좌표 넣으시면됩니다. 
* `item`에는 해당 좌표에 추가할 아이템을 입력하시면됩니다.

```java
slot(x, y, item, onClickEvent -> {
    // 해당 좌표에 있는 아이템을 클릭했을 때 실행할 코드..
});
```

* `onClickEvent`에는 클릭했을 떄 이벤트를 입력해주시면됩니다. 만약 클릭 이벤트를 적용하고 싶지 않다면 `onClickEvent`에 `null`을 입력하세요.

### 예시

```java
public static void newInventory(Player player) {
    ItemStack item = new ItemStack(Material.DIAMOND);

    InvLib invLib = InvLib.frame(6, Component.text("인벤토리"), () -> {
       slot(4, 2, item, onClickEvent -> {
           player.sendMessage(item.getType() + "을 클릭함");
       });
    });
}
```


## 인벤토리 열기

```java
InvLib.openFrame(player, inventory);
```

위 코드의 `inventory` 대신에 전에 제작한 `invLib`을 넣으면 됩니다. 그리고 `player`대신에 인벤토리가 열릴 플레이어 객체를 넣으면 됩니다.


## 완성 예시

플레이어가 명령어창에 /open이라고 입력하면 플레이어에게 인벤토리를 보여주고 해당 좌표에 있는 아이템을 클릭 시 해당 아이템의 타입을 알려주는 코드입니다.

```java
package io.github.invlib;

import io.github.invlib.lib.InvLib;
import net.kyori.adventure.text.Component;
import org.bukkit.Bukkit;
import org.bukkit.Material;
import org.bukkit.command.Command;
import org.bukkit.command.CommandSender;
import org.bukkit.entity.Player;
import org.bukkit.inventory.ItemStack;
import org.bukkit.plugin.java.JavaPlugin;
import org.jetbrains.annotations.NotNull;

import static io.github.invlib.lib.InvLib.*;

public final class MyPlugin extends JavaPlugin {

    ItemStack item = new ItemStack(Material.DIAMOND_SHOVEL);

    @Override
    public void onEnable() {
        Bukkit.getServer().getPluginCommand("open").setExecutor(this);
    }

    @Override
    public boolean onCommand(@NotNull CommandSender sender, @NotNull Command command, @NotNull String label, @NotNull String[] args) {
        if (sender instanceof Player player && command.getName().equals("open")) {
            InvLib invLib = InvLib.frame(6, Component.text("인벤토리"), () -> {
                slot(3, 2, item, onClickEvent -> {
                    player.sendMessage(item.getType() + "을 클릭함");
                });

                slot(6, 2, item, onClickEvent -> {
                    player.sendMessage(item.getType() + "을 클릭함");
                });
            });
            InvLib.openFrame(player, invLib);

            return true;
        }

        return false;
    }

    @Override
    public void onDisable() {

    }
}
```


### [InvLib - Inventory Function](https://github.com/kyungmin08g/invlib/wiki/InvLib-%E2%80%90-Inventory-Function)