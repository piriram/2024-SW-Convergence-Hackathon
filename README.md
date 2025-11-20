# Liner

<div align="center">

![splash](https://github.com/user-attachments/assets/fdcadbac-23f8-4124-90ad-0053051e398d)

**"온라인을 오프라인처럼, 가까운 회의 공간"**

[![Swift](https://img.shields.io/badge/Swift-5.9-orange.svg)](https://swift.org)
[![SwiftUI](https://img.shields.io/badge/SwiftUI-iOS%2017.0+-blue.svg)](https://developer.apple.com/xcode/swiftui/)
[![Xcode](https://img.shields.io/badge/Xcode-15.0+-blue.svg)](https://developer.apple.com/xcode/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

</div>

## 📌 프로젝트 개요

| 항목 | 내용 |
|------|------|
| **프로젝트명** | Liner |
| **개발 기간** | 2024.08 (약 2주) |
| **개발 인원** | iOS 1명 (개인 프로젝트) |
| **앱 소개** | 온라인 회의에 오프라인의 따뜻함을 더한 가상 오피스 & 회의 관리 앱 |
| **개발 환경** | iOS 17.0+ / Xcode 15.0+ |

### 🎯 핵심 가치

"화상 회의는 편리하지만, 팀원들의 얼굴을 보며 자연스럽게 소통하는 오프라인의 감성이 부족합니다."
Liner는 **가상 오피스 공간**과 **직관적인 회의 관리**를 통해 원격 근무 환경에서도 팀원 간의 유대감을 유지할 수 있도록 돕습니다.

<br>

## ✨ 핵심 기능

### 1. 🏢 가상 오피스 (Virtual Office)
- 팀원들의 실시간 온라인 상태를 한눈에 확인
- 사무실에 앉아있는 것처럼 언제든 자연스럽게 소통 가능
- 팀별로 분리된 공간으로 소속감 강화

### 2. 📅 직관적인 회의 스케줄링
- 날짜별 회의 일정 관리 (Previous/Next 네비게이션)
- 실시간 참여자 검색 및 선택
- 8가지 카테고리 태그로 회의 분류 (`#신규` `#긴급` `#코드리뷰` 등)
- 커스텀 태그 추가 기능으로 유연한 회의 관리

### 3. 🎥 실시간 화상 회의
- Grid 레이아웃 (3열)으로 최대 참여자 가시성 확보
- 마이크/스피커 실시간 제어
- 파일 공유 및 회의 종료 버튼
- 참여자별 음성 활성화 상태 표시

### 4. 🤖 AI 기반 회의록 자동 생성
- Lottie 애니메이션으로 AI 청취 상태 시각화
- 회의 종료 시 자동으로 요약된 회의록 생성
- 원문 보기 토글로 전체 내용 확인 가능
- 회의록 공유 기능 (1-Tap Share)

### 5. 🎨 몰입감 있는 UX/UI
- Glassmorphism 디자인으로 현대적인 감성
- Gradient 배경으로 공간감 부여
- Smooth Animation (0.3s easeInOut)으로 자연스러운 전환
- Lottie Animation으로 브랜드 정체성 강화

<br>

## 🛠 기술 스택

### Language
- **Swift 5.9**
  → 타입 안정성과 옵셔널 처리로 런타임 에러를 최소화하고, 현대적인 문법으로 가독성 높은 코드 작성

### Framework
- **SwiftUI**
  → 선언형 UI로 상태 변화에 따른 자동 렌더링 구현, Preview 기능으로 개발 속도 향상
  → `@State`, `@Binding`을 활용한 반응형 UI 설계로 데이터 흐름 단순화

- **UIKit (부분 활용)**
  → Lottie 애니메이션 통합을 위해 `UIViewRepresentable` 프로토콜로 UIKit과 SwiftUI 브릿지 구현

### External Library
- **Lottie (lottie-ios)**
  → 벡터 기반 애니메이션으로 다양한 화면 크기에서 품질 유지
  → JSON 기반 애니메이션으로 디자이너와의 협업 효율성 증대 (Splash, Sound Visualizer)

### Architecture & Pattern
- **MVVM (Model-View-ViewModel)**
  → View와 비즈니스 로직 분리로 테스트 용이성 확보 및 코드 재사용성 향상
  → (현재 ViewModel 폴더 구조만 준비, 향후 확장 예정)

- **Clean Architecture (설계 중)**
  → 레이어별 의존성 분리를 통해 유지보수성 향상 목표
  → 추후 Repository 패턴 도입 예정

### Data Management
- **In-Memory State Management**
  → SwiftUI의 `@State`, `@Binding`으로 가벼운 상태 관리
  → CoreData 도입 전 빠른 프로토타이핑을 위한 선택

<br>

## 🏗 아키텍처 및 설계

### 📂 프로젝트 구조

```
Liner/
├── LinerApp.swift              # App Entry Point
├── ContentView.swift           # Main Container
│
├── View/                       # Presentation Layer
│   ├── LoginView.swift         # 로그인 화면
│   ├── SidebarView.swift       # 좌측 네비게이션 & 회의 목록
│   ├── MeetingView.swift       # 화상 회의 메인 화면
│   ├── OfficeView.swift        # 가상 오피스 (팀원 현황)
│   ├── RequestView.swift       # 회의 생성 모달
│   └── LottieView.swift        # UIKit 브릿지 (애니메이션)
│
├── Model/                      # Data Layer
│   └── Meeting.swift           # Meeting, Participant 모델
│
├── ViewModel/                  # Business Logic Layer (구조 준비)
│   └── ViewModelExample.swift
│
├── DesignSystem/               # Design Assets
│   ├── Assets.xcassets/        # Images, Colors
│   ├── LogoAnimation.json      # Lottie: 스플래시 애니메이션
│   └── Sound.json              # Lottie: AI 음성 시각화
│
└── Extension/                  # Utility Extensions (구조 준비)
```

### 🔄 전체 플로우

```
1. [Splash Screen (3s Lottie Animation)]
           ↓
2. [LoginView] → 이메일/비밀번호 입력
           ↓
3. [ContentView: Two-Column Layout]
   ├─ [SidebarView]                      ├─ [MeetingView / OfficeView]
   │   ├─ 프로필 & 팀 선택                  │   ├─ 회의 진행 중: Grid + Controls
   │   ├─ 날짜 네비게이션                    │   ├─ AI 청취: Lottie Sound Animation
   │   ├─ 회의 목록 (ScrollView)            │   └─ 회의 종료: 자동 생성된 회의록
   │   └─ [+ Meeting] → [RequestView]
   │                       ↓
   │         회의 생성 (참여자, 시간, 태그 선택)
   └──────────────────────────────────────┘
```

### 🎨 사용한 디자인 패턴

#### 1️⃣ **UIViewRepresentable Pattern**
- SwiftUI에서 UIKit 컴포넌트를 사용하기 위한 브릿지 패턴
- Lottie 애니메이션을 SwiftUI 환경에서 활용

#### 2️⃣ **State-Driven UI Pattern**
- 단일 진실 공급원(Single Source of Truth) 원칙
- `@State`로 View 내부 상태 관리, `@Binding`으로 부모-자식 간 양방향 바인딩

#### 3️⃣ **Component-Based Architecture**
- 각 화면을 독립적인 View로 분리하여 재사용성 확보
- Preview를 통한 개별 컴포넌트 개발

<br>

## 💡 핵심 구현 내용

### 1. SwiftUI와 UIKit 브릿지: Lottie 애니메이션 통합

#### 📌 구현 배경
SwiftUI 프로젝트에서 Airbnb의 Lottie 라이브러리를 사용하려면 UIKit 기반의 `LottieAnimationView`를 SwiftUI에서 사용 가능하도록 변환해야 했습니다.

#### 💻 구현 코드 (`LottieView.swift:12`)

```swift
struct LottieView: UIViewRepresentable {
    typealias UIViewType = UIView
    var filename: String

    func makeUIView(context: UIViewRepresentableContext<LottieView>) -> UIView {
        let view = UIView(frame: .zero)

        let animationView = LottieAnimationView(name: filename)
        animationView.contentMode = .scaleAspectFit
        animationView.loopMode = .loop
        animationView.play()

        animationView.translatesAutoresizingMaskIntoConstraints = false
        view.addSubview(animationView)

        NSLayoutConstraint.activate([
            animationView.widthAnchor.constraint(equalTo: view.widthAnchor),
            animationView.heightAnchor.constraint(equalTo: view.heightAnchor)
        ])

        return view
    }

    func updateUIView(_ uiView: UIView, context: UIViewRepresentableContext<LottieView>) {}
}
```

#### 📈 기술적 의사결정
- **왜 이렇게 했는가?**
  - Lottie는 UIKit 기반이지만, 프로젝트는 SwiftUI로 구현 → 두 프레임워크 간 호환성 필요
  - `UIViewRepresentable` 프로토콜을 채택하여 UIKit View를 SwiftUI에서 사용 가능한 View로 래핑

- **이전 방식보다 나은 이유**
  - ❌ **직접 이미지 애니메이션**: 프레임별 이미지 필요 → 용량 큰 에셋, 디자인 수정 시 재작업
  - ✅ **Lottie JSON**: 벡터 기반으로 용량 작고, 디자이너가 After Effects에서 직접 수정 가능
  - ✅ **재사용성**: 파일명만 변경하면 다른 애니메이션도 즉시 적용 가능 (`LottieView(filename: "Sound")`)

#### 🎯 사용 사례
```swift
// MeetingView.swift:173 - AI가 회의 내용을 듣고 있음을 시각적으로 표현
LottieView(filename: "Sound")
    .frame(width: 150, height: 150)

Text("AI가 듣고 있어요!")
    .font(.system(size: 12))
```

---

### 2. 상태 기반 UI 전환: 회의 진행/종료 모드 자동 전환

#### 📌 구현 배경
회의 화면은 **진행 중**과 **종료 후** 두 가지 상태가 명확히 구분되며, 각 상태에 따라 완전히 다른 UI와 기능을 제공해야 했습니다.

#### 💻 구현 코드 (`MeetingView.swift:14`)

```swift
struct MeetingView: View {
    @State private var showDetails: Bool = false       // 참여자 그리드 표시 여부
    @State private var isMicOn: Bool = true            // 마이크 상태
    @State private var isSpeakerOn: Bool = true        // 스피커 상태
    @State private var isMeetingEnded: Bool = false    // 회의 종료 여부 (핵심 상태)

    var body: some View {
        VStack {
            // 1. 회의 헤더 (공통)
            // ...

            // 2. 상태에 따른 중간 영역 분기
            if isMeetingEnded {
                // 회의록 뷰
                VStack {
                    HStack {
                        Text("회의록")
                        Text("자동생성됨")
                            .background(Color(red: 0.85, green: 0.97, blue: 0.51))
                        // ...
                    }
                }
            } else {
                // AI 청취 애니메이션
                LottieView(filename: "Sound")
                Text("AI가 듣고 있어요!")
            }

            // 3. 하단 컨트롤 바 분기
            HStack {
                if isMeetingEnded {
                    // 회의록 공유 버튼
                    Button(action: {}) {
                        HStack {
                            Image(systemName: "paperplane.fill")
                            Text("회의록 공유")
                        }
                    }
                } else {
                    // 회의 제어 버튼들 (마이크, 스피커, 파일 공유, 나가기, 종료)
                    Button(action: { isMicOn.toggle() }) { /* ... */ }
                    Button(action: { isSpeakerOn.toggle() }) { /* ... */ }
                    // ...
                    Button(action: { isMeetingEnded = true }) {
                        Text("회의 종료")
                    }
                }
            }
        }
    }
}
```

#### 📈 기술적 의사결정
- **왜 이렇게 했는가?**
  - SwiftUI의 **선언형 UI 특성**을 활용하여 상태(`isMeetingEnded`) 하나로 전체 UI를 자동 재구성
  - `if-else` 분기로 상태별 뷰를 명확히 분리하여 가독성 확보
  - `@State` 프로퍼티 래퍼로 상태 변경 시 자동으로 뷰 리렌더링

- **이전 방식보다 나은 이유**
  - ❌ **UIKit 방식**: ViewController에서 `viewController.present()`, 뷰 숨김/표시 수동 관리 → 코드 복잡도 증가
  - ✅ **SwiftUI 선언형 방식**: 상태 변경만으로 UI 자동 업데이트 → 버그 감소, 코드 간결화
  - ✅ **단방향 데이터 플로우**: 상태가 UI의 유일한 진실 공급원 → 디버깅 용이

#### 🎯 사용자 경험 개선
```
[회의 중]
  → 참여자 Grid + 마이크/스피커 제어 + AI 애니메이션

[회의 종료 버튼 클릭]
  → `isMeetingEnded = true` (한 줄로 상태 변경)

[자동 전환]
  → 회의록 + 원문보기 토글 + 공유 버튼
```

---

### 3. 날짜 기반 회의 필터링: Dictionary를 활용한 효율적인 데이터 관리

#### 📌 구현 배경
회의 목록을 날짜별로 그룹화하여 표시하고, 사용자가 날짜를 변경할 때마다 해당 날짜의 회의만 필터링해야 했습니다.

#### 💻 구현 코드 (`SidebarView.swift:16`)

```swift
struct SidebarView: View {
    @State private var currentDate = Date()  // 선택된 날짜

    // 날짜를 키로, 회의 배열을 값으로 하는 Dictionary
    @State private var items: [Date: [(time: String, title: String, attendees: [Participant])]] = [
        Date(): [
            ("10:00", "데일리스크럼", []),
            ("14:00", "회의", []),
            ("09:00", "아침 미팅", [])
        ]
    ]

    var body: some View {
        // 날짜 네비게이션
        HStack {
            Button(action: {
                currentDate = Calendar.current.date(byAdding: .day, value: -1, to: currentDate) ?? currentDate
            }) {
                Image(systemName: "chevron.left")
            }

            Text(formattedDate(currentDate))

            Button(action: {
                currentDate = Calendar.current.date(byAdding: .day, value: 1, to: currentDate) ?? currentDate
            }) {
                Image(systemName: "chevron.right")
            }
        }

        // 회의 목록 (선택된 날짜의 회의만 표시)
        ScrollView {
            if let dailyItems = items[currentDate] {
                ForEach(dailyItems.sorted(by: { $0.time < $1.time }), id: \.time) { item in
                    Button(action: {
                        let meeting = Meeting(
                            title: item.title,
                            time: item.time,
                            attendees: item.attendees
                        )
                        selectedMeeting = meeting
                    }) {
                        HStack {
                            Text(item.time)
                            Spacer()
                            Text(item.title)
                        }
                    }
                }
            } else {
                Text("아직 일정이 없어요.")
            }
        }
    }

    // 날짜 포맷팅 (한국어)
    func formattedDate(_ date: Date) -> String {
        let formatter = DateFormatter()
        formatter.dateFormat = "M월 d일 (E)"
        formatter.locale = Locale(identifier: "ko_KR")
        return formatter.string(from: date)
    }
}
```

#### 📈 기술적 의사결정
- **왜 이렇게 했는가?**
  - `Dictionary<Date, [Meeting]>` 구조로 날짜별 회의를 O(1) 시간 복잡도로 조회
  - `Calendar.current.date(byAdding:)` 메서드로 날짜 연산을 안전하게 처리
  - Optional Binding(`if let`)으로 회의가 없는 날짜에 대한 안전한 처리

- **이전 방식보다 나은 이유**
  - ❌ **배열 + Filter**: 매번 전체 회의 배열을 순회하며 날짜 비교 → O(n) 시간 복잡도
  - ✅ **Dictionary 기반**: 날짜를 키로 직접 접근 → O(1) 시간 복잡도로 성능 향상
  - ✅ **확장성**: 추후 월별/주별 뷰 추가 시 동일한 패턴 재사용 가능

#### 🎯 사용자 경험
```
[8월 23일] → ["10:00 데일리스크럼", "14:00 회의"]
     ↓ (Previous 버튼 클릭)
[8월 22일] → "아직 일정이 없어요."
     ↓ (Next 버튼 클릭)
[8월 23일] → 다시 회의 목록 표시
```

<br>

## 🔍 개선점 및 회고

### ✅ 잘한 점

#### 1. **SwiftUI 선언형 사고의 체득**
- 처음에는 UIKit의 명령형 방식에 익숙해 `viewDidLoad`에서 뷰를 설정하는 것처럼 생각했습니다.
- SwiftUI의 `@State`와 조건부 렌더링을 학습하며, "상태가 변하면 UI도 자동으로 변한다"는 패러다임을 체득했습니다.
- 이를 통해 `MeetingView`에서 `isMeetingEnded` 하나로 복잡한 UI 전환을 간결하게 구현할 수 있었습니다.

#### 2. **UIKit-SwiftUI 브릿지 경험**
- Lottie 통합 과정에서 `UIViewRepresentable` 프로토콜을 직접 구현하며 두 프레임워크의 차이를 이해했습니다.
- 레거시 라이브러리를 최신 프레임워크에서 활용하는 방법을 배워, 실무에서 점진적 마이그레이션 시나리오에 대비할 수 있었습니다.

#### 3. **사용자 중심 UX 설계**
- "왜 이 버튼이 여기 있어야 하는가?"를 끊임없이 고민하며 UI를 구성했습니다.
- 회의 종료 후 자동으로 회의록 화면으로 전환되는 플로우는, 별도의 네비게이션 없이 자연스러운 다음 단계를 제시합니다.

---

### 🚀 개선할 점

#### 1. **MVVM 아키텍처 미완성**
**문제점:**
- ViewModel 폴더 구조만 준비하고, 실제로는 모든 로직이 View에 있습니다.
- `@State`로 관리되는 상태들이 View 내부에 산재하여 테스트가 어렵습니다.

**개선 방향:**
```swift
// Before: View에 비즈니스 로직 혼재
struct SidebarView: View {
    @State private var items: [Date: [Meeting]] = [:]
    @State private var currentDate = Date()
    // ...
}

// After: ViewModel로 분리
class MeetingViewModel: ObservableObject {
    @Published var items: [Date: [Meeting]] = [:]
    @Published var currentDate = Date()

    func fetchMeetings(for date: Date) {
        // API 호출 로직
    }

    func createMeeting(_ meeting: Meeting) {
        // 회의 생성 로직
    }
}

struct SidebarView: View {
    @StateObject private var viewModel = MeetingViewModel()
    // View는 순수하게 UI 렌더링만
}
```

**배운 점:**
구조를 미리 설계하는 것과 실제로 구현하는 것은 다릅니다. 다음 프로젝트에서는 작은 기능부터 MVVM을 완전히 적용하여 패턴을 내재화하겠습니다.

---

#### 2. **데이터 영속성 부재 (CoreData 미적용)**
**문제점:**
- 현재는 In-Memory 상태 관리로, 앱을 종료하면 모든 회의 데이터가 사라집니다.
- Mock 데이터만 있어 실제 사용 시나리오 검증이 불가능합니다.

**개선 방향:**
- CoreData 또는 SwiftData(iOS 17+) 도입으로 회의 데이터 영구 저장
- Repository 패턴으로 데이터 소스 추상화:
  ```swift
  protocol MeetingRepository {
      func fetchMeetings(for date: Date) async throws -> [Meeting]
      func saveMeeting(_ meeting: Meeting) async throws
  }

  // CoreData 구현체
  class CoreDataMeetingRepository: MeetingRepository { /* ... */ }

  // Mock 구현체 (테스트용)
  class MockMeetingRepository: MeetingRepository { /* ... */ }
  ```

**다음 단계:**
- CoreData Entity 설계 → `Meeting`, `Participant` 엔티티 생성
- NSPersistentContainer 설정
- CRUD 작업 ViewModel에서 처리

---

#### 3. **네트워크 통신 미구현**
**문제점:**
- 실제 화상 회의 기능 없음 (UI만 구현)
- AI 회의록 생성은 실제 API 연동이 아닌 UI 시뮬레이션

**개선 방향:**
- **WebRTC** 도입으로 실시간 화상 통신 구현
  - 참고 라이브러리: `GoogleWebRTC`, `Agora SDK`
- **OpenAI Whisper API** 연동으로 실제 음성 → 텍스트 변환
- **Async/Await** 패턴으로 비동기 네트워크 호출:
  ```swift
  class MeetingViewModel: ObservableObject {
      @Published var transcript: String = ""

      func generateTranscript(audioURL: URL) async {
          do {
              let result = try await OpenAIService.shared.transcribe(audioURL)
              await MainActor.run {
                  self.transcript = result
              }
          } catch {
              print("Transcription failed: \(error)")
          }
      }
  }
  ```

**배운 점:**
프로토타입 단계에서는 UI 중심 개발이 맞지만, 초기부터 API 스펙을 설계해두면 나중에 통합이 훨씬 수월합니다.

---

#### 4. **접근성(Accessibility) 고려 부족**
**문제점:**
- VoiceOver 사용자를 위한 레이블 미적용
- 색약자를 위한 컬러 대비 검증 부족
- Dynamic Type 미지원 (고정 폰트 사이즈)

**개선 방향:**
```swift
// Before
Text("회의록")
    .font(.system(size: 24))

// After
Text("회의록")
    .font(.title2)  // Dynamic Type 지원
    .accessibilityLabel("회의록 자동 생성됨")
    .accessibilityHint("탭하여 회의록 전체 보기")

Image(systemName: "mic.fill")
    .accessibilityLabel(isMicOn ? "마이크 켜짐" : "마이크 꺼짐")
```

**다음 단계:**
- Xcode Accessibility Inspector로 VoiceOver 테스트
- WCAG 2.1 기준 색상 대비 4.5:1 이상 확보

---

#### 5. **에러 핸들링 및 유효성 검사 미흡**
**문제점:**
- 회의 생성 시 입력값 검증 없음 (빈 제목, 과거 시간 등)
- 네트워크 오류, 데이터 로드 실패 시 사용자 피드백 없음

**개선 방향:**
```swift
class MeetingViewModel: ObservableObject {
    @Published var errorMessage: String?

    func createMeeting(title: String, date: Date) {
        guard !title.isEmpty else {
            errorMessage = "회의 제목을 입력해주세요."
            return
        }

        guard date > Date() else {
            errorMessage = "과거 시간에는 회의를 생성할 수 없습니다."
            return
        }

        // 회의 생성 로직
    }
}

// View에서
.alert("오류", isPresented: $viewModel.errorMessage.isNotNil()) {
    Button("확인", role: .cancel) { }
} message: {
    Text(viewModel.errorMessage ?? "")
}
```

---

### 📚 이 프로젝트를 통해 배운 것

1. **선언형 UI의 강력함**
   상태 하나로 복잡한 UI를 제어하는 SwiftUI의 철학을 이해했습니다. 명령형 방식보다 코드가 직관적이고 버그가 적다는 것을 체감했습니다.

2. **프레임워크 간 통합 능력**
   UIKit과 SwiftUI를 함께 사용하며, 레거시와 최신 기술을 조화롭게 활용하는 방법을 익혔습니다.

3. **UX를 고려한 개발**
   단순히 기능 구현을 넘어, "사용자가 이 화면에서 다음에 무엇을 원할까?"를 고민하며 플로우를 설계했습니다.

4. **아키텍처의 중요성**
   초기에 MVVM을 제대로 적용하지 않아 코드가 복잡해지는 것을 경험했습니다. 설계 단계에서 패턴을 확립하는 것이 얼마나 중요한지 배웠습니다.

---

### 💬 마지막으로

이 프로젝트는 제가 iOS 개발에 입문하며 SwiftUI의 기초를 다지는 데 큰 도움이 되었습니다.
완벽하지 않지만, **빠르게 시도하고 실패하며 배우는 과정** 자체가 가장 큰 성장이었습니다.

앞으로는 MVVM 완성, CoreData 통합, WebRTC 연동을 차례로 구현하여
**실제 사용 가능한 서비스 수준**으로 발전시키는 것이 목표입니다.

감사합니다! 🚀

<br>

---

## 🔗 Git Commit Convention

### Prefix 정리

- `design`: 뷰 그리기
- `feat`: 기능 구현
- `docs`: Readme 파일 같은 문서 파일을 만들거나 수정했을 때
- `fix`: 버그나 오류를 고쳤을 때
- `setting`: 세팅
- `merge`: 머지
- `chore`: 이외에 모든 것

### Commit 규칙

```bash
prefix: #이슈번호 - 이슈 내용

예시) git commit -m "feat: #1 - 회원가입 기능 구현"
```

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
