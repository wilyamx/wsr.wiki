Requires to `import WSRComponents` before using it.

## Basic Components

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

## Navigation Bar

```
class WSRENavigationBar: WSRNavigationBar {
    
    private lazy var titleLabel: UILabel = {
        let view = UILabel()
        view.font = .wsr_section
        view.textColor = .textLight
        view.textAlignment = .center
        return view
    }()
    
    private lazy var profileImageView: UIImageView = {
        let view = UIImageView(image: UIImage(systemName: "person.crop.circle.fill")?
            .withRenderingMode(.alwaysTemplate))
        view.contentMode = .scaleAspectFit
        view.tintColor = .accent
        view.backgroundColor = .mainBackground
        view.layer.cornerRadius = 22
        view.contentMode = .scaleAspectFill
        view.clipsToBounds = true
        return view
    }()
    
    private lazy var closeButton: WSRButton = {
        let configuration = UIImage.SymbolConfiguration(pointSize: 30)
        let image = UIImage(systemName: "xmark", withConfiguration: configuration)?
            .withRenderingMode(.alwaysTemplate)

        let view = WSRButton(image: image)
        view.tintColor = .textLight
        view.setBackgroundColor(.clear, for: .normal)
        return view
    }()
    
    var title: String = "" { didSet {
        titleLabel.text = title
    } }
    
    var closeTapHandlerAsync: ((WSRButton) async -> Void)?
    var profileTapHandlerAsync: ((UIImageView) async -> Void)?
    
    // MARK: - Navigation Button Options
    
    var showDismissButtonOnly: Bool = false { didSet {
        profileImageView.isHidden = false
        closeButton.isHidden = false

        UIView.animate(withDuration: 0.2) { [weak self] in
            self?.profileImageView.alpha = 0
            self?.closeButton.alpha = 1
        } completion: { [weak self] _ in
            self?.profileImageView.isHidden = true
        }
    } }
    
    var showProfileButtons: Bool = false { didSet {
        profileImageView.isHidden = false
        closeButton.isHidden = false

        UIView.animate(withDuration: 0.2) { [weak self] in
            self?.profileImageView.alpha = 1
            self?.closeButton.alpha = 1
        } completion: { [weak self] _ in
            
        }
    } }
    
    // MARK: - Setups
    
    override func setupLayout() {
        addSubviews([
            titleLabel,
            profileImageView,
            //invitationButton,
            //moreButton,
            closeButton
        ])
        
        titleTextAttributes = [NSAttributedString.Key.backgroundColor: UIColor.mainBackground,
                               NSAttributedString.Key.foregroundColor: UIColor.textLight,
                               NSAttributedString.Key.font: UIFont.wsr_body]
    }
    
    override func setupConstraints() {
        titleLabel.left == left + 74
        titleLabel.right == right - 74
        titleLabel.height == 50
        titleLabel.centerY == centerY
        
        profileImageView.left == left + 22
        profileImageView.bottom == bottom - 5
        profileImageView.width == 44
        profileImageView.height == 44
        
        closeButton.right == right - 18
        closeButton.width == 44
        closeButton.height == 44
        closeButton.centerY == centerY
    }
    
    override func setupActions() {
        let tapRecognizer = UITapGestureRecognizer(target: self, action: #selector(profileImageTapped(_:)))
        profileImageView.isUserInteractionEnabled = true
        profileImageView.addGestureRecognizer(tapRecognizer)
        
        closeButton.tapHandlerAsync = { [weak self] _ in
            guard let self else { return }
            await closeTapHandlerAsync?(closeButton)
        }
    }
    
    // MARK: - Actions
    
    @objc
    func profileImageTapped(_ sender: UITapGestureRecognizer) {
        Task { await profileTapHandlerAsync?(profileImageView) }
    }
}
```

```
class WSREComponentsCoordinator: WSRCoordinatorProtocol {
    func showPresentViewController(on parentViewController: UIViewController) {
        let viewController = WSREPresentViewController()
        //viewController.coordinator = self

        let navigationController = UINavigationController(navigationBarClass: WSRENavigationBar.self,
                                                          toolbarClass: nil)
        navigationController.modalPresentationStyle = .overFullScreen
        //navigationController.transitioningDelegate = viewController.fadeInAnimator
        navigationController.viewControllers = [viewController]

        parentViewController.present(navigationController, animated: true)
    }
}
```

```
class WSREPresentViewController: WSREViewController {
    
    private var navigationBar: WSRENavigationBar? {
        navigationController?.navigationBar as? WSRENavigationBar
    }
    
    // MARK: - Setups
    
    override func setupNavigation() {
        navigationBar?.title = "Present View Controller"
    }
    
    override func setupLayout() {
        super.setupLayout()
        
        let randomInt = Int.random(in: 0..<2)
        if randomInt == 0 {
            navigationBar?.showProfileButtons = true
        }
        else if randomInt == 1 {
            navigationBar?.showDismissButtonOnly = true
        }
    }
    
    override func setupActions() {
        navigationBar?.profileTapHandlerAsync = { _ in
            wsrLogger.info(message: "navigationBar?.profileTapHandlerAsync")
        }
        
        navigationBar?.closeTapHandlerAsync = { [weak self] _ in
            self?.dismiss(animated: true)
        }
    }
}
```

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
        .register(in: viewController)
    }
}
```

## Collection Views

## Activity Indicator
