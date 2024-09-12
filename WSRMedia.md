Requires to `import WSRMedia` before using it.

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