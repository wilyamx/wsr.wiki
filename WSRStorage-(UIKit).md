Requires to `import WSRStorage` before using it.

## WSRUserDefaultCodable

## UserDefaults + Property Wrapper (UIKit)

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