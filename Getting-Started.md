A lightweight, pure-Swift library for customizing your components and apply swift concurrency.

## WSRComponents

UI Declaration

```
private lazy var containerView: WSRView = {
    let view = WSRView()
    view.backgroundColor = .white
    view.layer.cornerRadius = 12
    return view
}()
```
```
private lazy var verticalStackView: UIStackView = {
    let view = UIStackView()
    view.axis = .vertical
    view.spacing = 0
    view.alignment = .leading
    return view
}()
```
```
private lazy var titleTextLabel: UILabel = {
    let view = UILabel()
    view.textAlignment = .center
    view.font = .wsr_title
    view.textColor = .text
    view.lineBreakMode = .byCharWrapping
    view.text = "New Chat Room"
    return view
}()
```
```
private lazy var roomTextField: WSRTextField = {
    let view = WSRTextField()
    view.borderStyle = .roundedRect
    return view
}()
```
```
private lazy var createButton: WSRButton = {
    let view = WSRButton()
    view.text = "CREATE"
    view.colorStyle = .active
    view.isEnabled = false
    view.layer.cornerRadius = 8
    return view
}()
```

Actions and Bindings

```
override func setupBindings() {
    roomTextField.textPublisher
        .sink { [weak self] text in
            guard let text else { return }
            self?.createButton.isEnabled = !text.isEmpty
        }
        .store(in: &cancellables)
}

override func setupActions() {
    roomTextField.becomeFirstResponder()
    
    createButton.tapHandlerAsync = { _ in
        wsrLogger.info(message: "createButton.tapHandlerAsync")
    }
    cancelButton.tapHandler = { [weak self] _ in
        self?.roomTextField.resignFirstResponder()
        self?.passwordTextField.resignFirstResponder()
        self?.navigationController?.popViewController(animated: true)
    }
}
```

Keyboard

```
override func setupActions() {
    roomTextField.becomeFirstResponder()
    keyboardAppear = self
}

extension WSRECreateChatRoomViewController: ViewControllerKeyboardAppear {
    func willShowKeyboard(frame: CGRect, duration: TimeInterval, curve: UIView.AnimationCurve) {
        containerViewCenterYConstraint?.constant = -abs((verticalStackView.frame.height) - frame.height) - 40
        UIView.animate(withDuration: duration, delay: 0, options: curve.animationOptions) { [weak self] in
            self?.view.layoutIfNeeded()
        }
    }

    func willHideKeyboard(frame: CGRect, duration: TimeInterval, curve: UIView.AnimationCurve) {
        containerViewCenterYConstraint?.constant = 0
        UIView.animate(withDuration: duration, delay: 0, options: curve.animationOptions) { [weak self] in
            self?.view.layoutIfNeeded()
        }
    }
}
```

## WSRNetworking

## WSRUtils
