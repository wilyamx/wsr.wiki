Requires to `import WSRCommon` before using it.

## Async Alert

```
class WSREPresentViewController: WSREViewController {
    override func setupActions() {
        alertButton.tapHandlerAsync = { [weak self] _ in
            guard let self else { return }
            
            let isDelete = await showChatRoomDeleteAlert(in: self, chatName: "Lorem Ipsum")
            let password = await showChatRoomPasswordAlert(in: self, chatName: "Lorem Ipsum")
            debugPrint("Alert selection: isDelete? \(isDelete), password? \(password ?? "??")")
        }
    }

    // MARK: - Alert
        
    @MainActor
    @discardableResult
    private func showChatRoomDeleteAlert(in viewController: UIViewController, chatName: String) async -> Bool {
        return await WSRAsyncAlertController<Bool>(
            message: "Are you sure you want to delete the chat room \(chatName) and all it's messages?",
            title: "Delete confirmation"
        )
        .addButton(title: "Yes, I want to delete this chat room", style: .destructive, returnValue: true)
        .addButton(title: "Cancel", returnValue: false)
        .tintColor(color: UIColor.accent)
        .register(in: viewController)
    }
    
    @MainActor
    @discardableResult
    private func showChatRoomPasswordAlert(in viewController: UIViewController, chatName: String) async -> String? {
        return await AsyncInputAlertController<String>(
            title: "\(chatName) requires a password",
            message: "Please enter the password."
        )
        .addButton(title: "Ok")
        .tintColor(color: UIColor.accent)
        .register(in: viewController)
    }
}
```