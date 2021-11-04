# Identity

```cpp
QUATERNION Identity()
```

クォータニオンの回転無しを表します

```cpp
QUATERNION Q;
Quaternion q;

// 回転を初期化
Q = q.Identity();

while (ProcessMessage() == 0)
{
    // 回転リセット
    if (keyState[KEY_INPUT_R] == 1)
    {
        Q = q.Identity();
    }
}