# 説明
オブジェクトの位置

```cpp
// ベクトル
VECTOR dir;

// クォータニオン
QUATERNION Q;

// +Z軸のベクトルを返す。自分の正面
if (keyState[KEY_INPUT_W] == 1)
{
    dir = Transform.Forward(Q, Vector.Forward());
}
else
{
    dir = Vector.Zero();
}
```

# Public関数
|[[Forward]]|+Z軸のベクトルを返す(正規化されてるか不明)|
----|----