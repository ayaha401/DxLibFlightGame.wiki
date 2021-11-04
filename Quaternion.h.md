# 説明
クォータニオン

# Public関数

|[[Identity]]|回転無しを表す|
----|----
|[[RotationQuaternion]]|回転クォータニオン。軸の Vec3 axis で double radian 回転する|
|[[QuaternionToMatrix]]|クォータニオンから回転行列変換を行う|
|[[Dot]]|クォータニオン同士の内積|

# Private変数
|epsilon|イプシロン(ε)極小の値を表す|
----|----

# オペレーター
|[[QUATERNION operator*(QUATERNION lhs, QUATERNION rhs)]]|クォータニオン同士の乗算<br>lhs * rhs != rhs * lhs(乗算の交換法則は成り立たない)|
----|----
|[[VECTOR operator*(QUATERNION rotation, VECTOR point)]]|クォータニオンとVECTORを使ってVECTORを返す|
