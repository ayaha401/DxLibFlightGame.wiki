# 説明
デバッグ用のグリッド線を描画する<br>

```cpp
ShowGrid _showGrid;

// 色を設定
_showGrid.SetGridColor(255, 0, 255);

while (ProcessMessage() == 0)
{
        // 画面をクリア
        ClearDrawScreen();

        // デバッグ用地面を作成
	_showGrid.MakeGrid(TRUE, 20, 5000.0f);

        // 裏画面の内容を表画面に反映
        ScreenFlip();
}
```

# Public関数
| [[SetGridColor]] | デバッグ用のグリッド線の色を設定 |
----|----
|[[MakeGrid]]|デバッグ用のグリッド線を作成|
