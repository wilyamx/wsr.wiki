Requires to `import WSRMedia` before using it.

## Image Cache

## FileLoader

```
final class SNKHomeViewModel {
    private let fileLoader = WSRFileLoader()

    func loadGameConfiguration(from filename: String) async throws {
        guard SNKConstants.shared.gameConfig == nil else { return }

        SNKConstants.shared.gameConfig = try await fileLoader.loadJSON(
            SNKConstants.DEFAULT_GAME_CONFIG_FILE, SNKGameConfiguration.self
        ) as? SNKGameConfiguration
    }
}

Task {
    do {
        try await viewModel.loadGameConfiguration(from: SNKConstants.DEFAULT_GAME_CONFIG_FILE)
        await viewModel.loadUserGameProgress(of: SNKConstants.shared.activeUser)
    } catch {
        if let error = error as? WSRFileLoaderError {
            Task { await error.showAlert(in: self) }
        }

        // force to play the casual gameplay if error load game config
        SNKConstants.shared.playMode = false
    }
}
```

## Sound

```
public typealias WSRSound = WSRSoundPlayer.WSRSound

public extension WSRSound {
    static let move = WSRSound(name: "move", withExtension: "mp3")
    static let foodCollect = WSRSound(name: "collectCoin", withExtension: "wav")
    static let gameOver = WSRSound(name: "game-over-arcade", withExtension: "mp3")
    static let hiscore = WSRSound(name: "audienceApplauding", withExtension: "mp3")
    static let stageComplete = WSRSound(name: "levelUp", withExtension: "mp3")
    static let stageWelcome = WSRSound(name: "advertising-logo", withExtension: "mp3")
    static let background = WSRSound(name: "typical-trap-loop", withExtension: "mp3")
}
```

```
class SNKSnakeGame {

    // sound effects
    private let collectSoundPlayer = WSRSoundPlayer(sound: .foodCollect, enabled: SNKConstants.shared.characterSound)

    private let gameOverSoundPlayer = WSRSoundPlayer(sound: .gameOver, enabled: SNKConstants.shared.alertSound)

    private let bgSoundPlayer = WSRSoundPlayer(sound: .background, enabled: SNKConstants.shared.backgroundSound, numberOfLoops: -1)

    //...
    
    collectSoundPlayer.play()
    
    bgSoundPlayer.play()
    bgSoundPlayer.stop()
}
```