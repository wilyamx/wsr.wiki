Requires to `import WSRStorage` before using it.

## UserDefaults + Property Wrapper

```
final class SNKConstants: NSObject {

    static var shared = SNKConstants()

    enum SNKKeys: String {
        case activeUser = "activeUser"
        case leaderboard = "leaderboard"
    }

    @WSRUserDefaultsReadAndWrite(SNKKeys.activeUser.rawValue, default: "")
    var activeUser: String

    @WSRUserDefaultCodable(SNKKeys.leaderboard.rawValue)
    var leaderboard: [SNKLeaderboardItemInfo]?
}

SNKConstants.shared.activeUser = value
SNKConstants.shared.leaderboard = []
```

## @WSRUserDefaults_UIKit

```
@WSRUserDefaults_UIKit("name", default: "Default Name 1") private var name: String
```

## @WSRUserDefaultsReadOnly

```
@WSRUserDefaultsReadOnly("name", defaultValue: "Default Name 2") private var nameGetter: String
```

## @WSRKeychain_UIKit
