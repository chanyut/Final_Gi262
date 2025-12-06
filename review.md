# รีวิวโครงการ (Review)

## 1. Summary (สรุป)

- เล่นได้ มีระบบ Entity-Weapon hierarchy ที่ชัดเจน มีการสุ่มสร้าง Map และวาง Item แต่พบปัญหาเรื่อง Naming Convention ที่ไม่สม่ำเสมอ มีโค้ดบางส่วนที่ยังไม่ได้ implement และอาจมี Null Reference issues

## 2. Code Quality Review

- **Naming Convention:**
  - พบการตั้งชื่อไฟล์/class ที่ไม่สอดคล้องกับมาตรฐาน C# (ควรขึ้นต้นด้วยตัวพิมพ์ใหญ่)
    - `melee.cs`, `rang.cs` ควรเป็น `Melee.cs`, `Range.cs`
    - `player.cs` ควรเป็น `Player.cs`
    - `map.cs`, `mapgen.cs` ควรเป็น `Map.cs`, `MapGen.cs`
    - `ammo.cs`, `swod.cs` (typo - ควรเป็น `Sword.cs`), `thisweapon.cs` ควรเป็น `Ammo.cs`, `Sword.cs`, `ThisWeapon.cs` หรือชื่อที่สื่อความหมายมากกว่า
- **Code Structure:**
  - มีการใช้ inheritance hierarchy ที่ดี (`Entity` → `player/melee/rang`, `Item` → `Weapon` → `thisweapon` → `BasicGun/swod`)
  - แต่มี abstract methods/virtual methods หลายตัวที่ยังไม่ได้ implement จริง (empty body) ทำให้ฟีเจอร์ิาจจะไม่สมบูรณ์
- **Correctness:**
  - พบการใช้ `GameObject.Find("player")` ใน `Start()` ซึ่งอาจล้มเหลวหาก player object ยังไม่ถูก instantiate หรือชื่อไม่ตรงกัน
  - `mapgen.cs` เป็นไฟล์ว่างเปล่า (ไม่มี logic อะไรเลย)
  - ตัวแปร `items` ใน `player.cs` ถูกประกาศแต่ไม่ได้ใช้งาน
- **Readability:**
  - โค้ดภายใน method ส่วนใหญ่อ่านเข้าใจได้ แต่ควรปรับปรุงการตั้งชื่อให้สื่อความหมายมากขึ้น

## 3. Data Structure Analysis (การวิเคราะห์การใช้ Data Structures)

- **Usage:**
  - `List<Vector2Int>`: ใช้ใน `map.cs` (`availableFloorPositions`) เพื่อเก็บตำแหน่งพื้นที่ว่างสำหรับการวาง item และ exit
  - `Array`: ใช้หลายจุด เช่น `GameObject[] floorsPrefab`, `GameObject[] itemPrefabs`, `Item[] items` (แต่ตัวหลังไม่ได้ใช้งาน)
- **Assessment:**
  - การใช้ `List<Vector2Int>` เหมาะสมมากสำหรับการจัดการตำแหน่งที่สามารถวางของได้ เพราะสามารถลบตำแหน่งที่ใช้ไปแล้วได้ง่าย (dynamic)
  - มีการใช้ `RemoveAt()` เพื่อป้องกันการวางของซ้ำตำแหน่งเดียวกัน ซึ่งเป็นแนวคิดที่ดี
  - อาจพิจารณาใช้ `Queue<Vector2Int>` หรือ `Stack<Vector2Int>` หากต้องการ FIFO/LIFO pattern แต่สำหรับการสุ่มแล้ว `List` เหมาะสมที่สุด
  - ไม่พบการใช้ Data Structure ที่ซับซ้อนเช่น `Dictionary`, `LinkedList`, `Queue`, `Stack` ซึ่งอาจเป็นโอกาสในการพัฒนาโครงงานให้แสดงความเข้าใจในเนื้อหาวิชามากขึ้น

## 4. Code References for Potential Bugs (ชี้จุดโค้ดที่อาจเกิดบั๊ก)

### Bug 1: Null Reference Exception

File: `Assets/code/Enamy/melee.cs`
Location: `line 11-14` (method `Start()`)
Snippet:

```csharp
protected override void Start()
{
    target = GameObject.Find("player").transform;
}
```

Issue: `GameObject.Find("player")` จะคืนค่า `null` หากไม่พบ GameObject ที่ชื่อ "player" (case-sensitive) ซึ่งจะทำให้เกิด `NullReferenceException` เมื่อเรียกใช้ `.transform`
Reproduce: สร้าง enemy object ก่อนที่ player จะถูก instantiate หรือ player object มีชื่อที่ไม่ตรงกับ "player" (เช่น "Player")
Recommendation: เพิ่ม null check หรือใช้ `FindObjectOfType<player>()` หรือใช้ tag แทน และอย่างไรก็ตามอาจจะเพิ่ม Debug.LogWarning เพื่อให้เห็น error/warning ใน console จะได้เจอจุดที่เกิดปัญหาได้ง่ายๆ:

```csharp
GameObject playerObj = GameObject.FindGameObjectWithTag("Player");
if (playerObj != null)
    target = playerObj.transform;
```

### Bug 2: Null Reference Exception

File: `Assets/code/Enamy/rang.cs`
Location: `line 11-14` (method `Start()`)
Snippet:

```csharp
protected override void Start()
{
    target = GameObject.Find("player").transform;
}
```

Issue: เหมือนกับ Bug 1 - อาจเกิด `NullReferenceException`
Recommendation: ใช้วิธีเดียวกับที่แนะนำใน Bug 1

### Bug 3: Unused Variable and Incomplete Implementation

File: `Assets/code/player/player.cs`
Location: `line 13` และ `line 28-31`
Snippet:

```csharp
private Item[] items; // line 13

public void Collect(Item item) // line 28-31
{
    // empty
}
```

Issue: ตัวแปร `items` ถูกประกาศแต่ไม่ได้ใช้งานเลย และ method `Collect` ยังไม่ได้ implement ทำให้ระบบ item collection ไม่ทำงาน

### Bug 4: Inconsistent Weapon System

File: `Assets/code/weapon/BasicGun.cs`
Location: `line 7-14` (method `Equip()`)
Snippet:

```csharp
public override void Equip(player player)
{
    GameObject gunInstance = Instantiate(this.gameObject);
    Weapon gunComponent = gunInstance.GetComponent<Weapon>();
    player.EquipWeapon(gunComponent);
}
```

Issue: การ `Instantiate(this.gameObject)` จะสร้าง instance ใหม่ของ weapon ทุกครั้งที่เรียก `Equip` ซึ่งอาจทำให้มี GameObject ซ้ำซ้อนใน scene และเกิด memory leak
Recommendation: ปรับโครงสร้างให้ instantiate weapon แค่ครั้งเดียว หรือทำลาย instance เก่าก่อน หรือใช้ object pooling หรืออาจจะออกแบบให้ instantiate จาก prefab แทน เพื่อป้องกัยไม่ให้ initial state ของ gun ผิดพลาด เช่น มีการเปลี่ยนแปลง attribute ใน gameObject ใน scene แบบไม่ตั้งใจ

### Bug 5: Empty Virtual Methods

File: `Assets/code/weapon/thisweapon.cs`
Location: `line 7-11` (method `DealDamage()`)
Snippet:

```csharp
public virtual void DealDamage(Entity target)
{
    // empty
}
```

Issue: Method นี้ถูกเรียกใช้ใน `swod.cs` จาก `base.DealDamage(...)` แต่ไม่มี implementation จริง ทำให้การโจมตีไม่เกิดผล
Recommendation: implement logic การทำ damage จริง หรือ:

```csharp
public virtual void DealDamage(Entity target)
{
    if (target != null)
    {
        target.takeDamage((int)attackPower);
    }
}
```
