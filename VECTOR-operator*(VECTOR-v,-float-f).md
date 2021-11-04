# VECTOR operator*(VECTOR v, float f)

VECTOR * floatを可能にします

```cpp
VECTOR playerPosition;
VECTOR dir;
const float MOVE_SPEED = 10.0f;

dir = Vector.Forward();
while (ProcessMessage() == 0)
{
    playerPosition = VAdd(playerPosition, dir * MOVE_SPEED);
}

```

# VECTOR operator*(float f, VECTOR v)
float * VECTORを可能にします

```cpp
VECTOR playerPosition;
VECTOR dir;
const float MOVE_SPEED = 10.0f;

dir = Vector.Forward();
while (ProcessMessage() == 0)
{
    playerPosition = VAdd(playerPosition, MOVE_SPEED * dir);
}

```