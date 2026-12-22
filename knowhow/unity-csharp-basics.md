# Unity / C# 클린 코드 체크리스트

Unity 프로젝트를 진행하면서 기본으로 지킬 규칙입니다.  
코드를 작성하거나 리뷰할 때 이 목록을 먼저 확인합니다.

---

## 언제 쓰나

- 새 스크립트를 만들 때
- `Update` / `FixedUpdate` / `LateUpdate`에 로직을 넣을 때
- 이벤트, UI, 매니저 클래스를 연결할 때
- “일단 돌아가게” 짠 코드를 정리할 때

---

## 규칙

### 1. `Update`에서 GC 스파이크를 만들지 않는다

매 프레임 호출되는 함수에서는 힙 할당을 피합니다.

- `new`로 컬렉션, 배열, 클래스를 매 프레임 만들지 않는다.
- `string` 연결(`+`)이나 `$"..."` 보간을 `Update`에서 반복하지 않는다.
- LINQ (`Where`, `Select`, `ToList`)는 핫 패스에서 쓰지 않는다.
- 박싱이 생기는 코드(값 타입을 `object`나 인터페이스로 넘기는 경우)를 조심한다.
- 자주 생성/삭제하는 오브젝트는 `Instantiate` / `Destroy` 대신 오브젝트 풀을 검토한다.

```csharp
// 피할 예: 매 프레임 문자열과 리스트를 새로 만듦
void Update()
{
    debugText.text = "HP: " + hp;
    var enemies = FindObjectsOfType<Enemy>().ToList();
}

// 권장: HP가 바뀔 때만 UI를 갱신하고, 적 목록은 미리 모아 둔다
[SerializeField] Text debugText;
[SerializeField] List<Enemy> enemies = new List<Enemy>();
int hp;

void SetHp(int value)
{
    hp = value;
    debugText.text = $"HP: {hp}";
}
```

참고: 위 권장 코드의 `$"HP: {hp}"`는 `SetHp`처럼 값이 바뀔 때만 호출합니다. `Update`에서 매 프레임 보간하면 다시 GC 할당이 생깁니다.

### 2. 이벤트는 구독과 해지를 짝으로 맞춘다

`OnEnable`에서 구독했다면 `OnDisable`에서 해지합니다.  
해지를 빼먹으면 파괴된 객체가 호출되거나, 씬을 다시 로드할 때 중복 호출이 납니다.

```csharp
void OnEnable()
{
    playerHealth.OnDied += HandlePlayerDied;
}

void OnDisable()
{
    playerHealth.OnDied -= HandlePlayerDied;
}
```

- 람다로 구독하면 같은 인스턴스로 해지하기 어렵습니다. 가능하면 메서드 그룹을 씁니다.
- `static` 이벤트는 구독 수명이 더 길어서, 해지를 더 엄격히 지킵니다.

### 3. 결합도를 낮춘다

다른 오브젝트의 구체 클래스에 깊게 의존하지 않습니다.

- 직접 참조가 필요하면 `[SerializeField]`로 인스펙터에서 연결한다.
- 여러 시스템이 반응해야 하면 이벤트나 인터페이스를 사용한다.
- `FindObjectOfType`, `GameObject.Find`는 초기화 때가 아니면 쓰지 않는다.
- 싱글톤 매니저는 정말 전역이어야 할 때만 둔다. UI, 사운드, 입력까지 전부 매니저에 넣지 않는다.

### 4. `public` 필드보다 `[SerializeField]`를 쓴다

인스펙터에 보여야 하는 값은 `private` + `[SerializeField]`로 둡니다.  
외부에서 읽기만 필요하면 프로퍼티로 공개합니다.

```csharp
public class PlayerMove : MonoBehaviour
{
    [SerializeField] float moveSpeed = 5f;

    public float MoveSpeed => moveSpeed;
}
```

`public` 필드는 다른 스크립트가 어디서든 값을 바꿀 수 있어, 버그 원인을 찾기 어려워집니다.

### 5. 참조는 캐싱한다

`GetComponent`, `Camera.main`, `transform` 반복 조회는 필요할 때 한 번만 하고 필드에 저장합니다.

```csharp
Rigidbody body;

void Awake()
{
    body = GetComponent<Rigidbody>();
}
```

### 6. 이름과 책임을 분명히 한다

- 클래스 이름은 역할이 보이게 짓는다. `Manager`, `Controller`만으로는 부족하면 `PlayerMove`, `EnemySpawner`처럼 구체화한다.
- 한 스크립트에 입력, 이동, 애니메이션, UI를 모두 넣지 않는다.
- 매직 넘버는 상수나 `[SerializeField]` 값으로 뺀다.
- `bool` 이름은 `isDead`, `canJump`처럼 상태가 읽히게 짓는다.

### 7. Unity 생명주기를 목적에 맞게 쓴다

| 함수 | 용도 |
| --- | --- |
| `Awake` | 자기 컴포넌트 캐싱, 내부 초기화 |
| `OnEnable` / `OnDisable` | 이벤트 구독 / 해지 |
| `Start` | 다른 오브젝트와의 연결이 끝난 뒤 초기화 |
| `Update` | 입력, 타이머처럼 매 프레임 필요한 일 |
| `FixedUpdate` | 물리 연산 |
| `LateUpdate` | 카메라처럼 다른 오브젝트 이동 이후 처리 |

물리 이동을 `Update`에서 처리하거나, 입력을 `FixedUpdate`에서만 받으면 프레임에 따라 조작감이 흔들릴 수 있습니다.

### 8. null과 파괴된 오브젝트를 구분한다

Unity 오브젝트는 `Destroy` 이후 C# 참조가 남아 있어도 `== null`이 true가 될 수 있습니다.  
코루틴이나 이벤트 콜백에서는 대상이 아직 유효한지 확인합니다.

### 9. 보안 관점을 같이 본다

게임 클라이언트는 플레이어 PC에서 실행되므로, 클라이언트가 보낸 값을 그대로 믿으면 안 됩니다.

- 점수, 재화, 쿨타임, 위치처럼 중요한 값은 가능하면 서버 또는 신뢰할 수 있는 권한 쪽에서 검증한다.
- 클라이언트 메모리의 평문 값만으로 승패나 보상을 확정하지 않는다.
- 디버그 치트 키, 개발자 콘솔, 로그에 민감한 로직이 빌드에 남지 않게 한다.

학습 단계의 싱글 플레이라도, “이 값이 조작되면 게임이 어떻게 깨지는가”를 한 번씩 적어 둡니다.

---

## 작성 직후 빠른 점검

- [ ] `Update`에서 매 프레임 `new`, 문자열 연결, LINQ를 쓰지 않았는가
- [ ] 이벤트 구독과 해지가 짝이 맞는가
- [ ] `public` 필드 대신 `[SerializeField]`를 썼는가
- [ ] `GetComponent` / `Find` 결과를 캐싱했는가
- [ ] 클래스 책임이 한곳에 몰려 있지 않은가
- [ ] 물리와 입력 처리를 생명주기에 맞게 나눴는가
- [ ] 중요한 게임 값이 클라이언트에서만 결정되고 있지 않은가

---

## 면접에서 말할 포인트

1. **왜 `Update`에서 GC를 조심하나요?**  
   매 프레임 할당이 쌓이면 GC가 돌 때 프레임이 끊깁니다. 게임에서는 평균 FPS보다 순간 끊김이 더 크게 느껴집니다.
2. **왜 이벤트 해지가 필요한가요?**  
   구독이 남으면 파괴된 객체가 호출되거나, 같은 이벤트가 여러 번 실행됩니다. 씬 전환이 있는 게임에서 특히 자주 발생합니다.
3. **왜 `public` 필드 대신 `[SerializeField]`를 쓰나요?**  
   인스펙터 연결은 유지하면서, 다른 스크립트가 내부 상태를 함부로 바꾸지 못하게 캡슐화할 수 있습니다.
