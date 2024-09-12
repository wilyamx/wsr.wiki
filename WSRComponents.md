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

## Collection Views

```
final class WSREChatRoomListViewModel {
    enum Section: Int, Hashable, Comparable  {
        static func < (lhs: Self, rhs: Self) -> Bool {
            lhs.rawValue < rhs.rawValue
        }

        case myRooms = 0
        case otherRooms
        case whole
    }

    enum Item: Hashable {
        case noData
        case room(ItemInfo)
    }

    struct ItemInfo: Hashable, Codable {
        static func == (lhs: ItemInfo, rhs: ItemInfo) -> Bool {
            lhs.hashValue == rhs.hashValue
        }

        var roomId: Int
        var name: String
        var preview: String
        var hasPassword: Bool
        var imageUrlString: String
    }

    @Published var items: [Section: [Item]] = [:]
    
    private var itemsDataSource: [Section: [Item]] = [:]
    
    func load() async {
        items = [
            .myRooms: [
                .room(ItemInfo(roomId: 100, name: "Lorem", preview: "Lorem: Ipsum dolor",
                               hasPassword: false, imageUrlString: "")),
                .room(ItemInfo(roomId: 101, name: "Consectetur", preview: "Consectetur: adipiscing elitr",
                               hasPassword: false, imageUrlString: "")),
                .room(ItemInfo(roomId: 102, name: "Veniam", preview: "Veniam: quis nostrud exercitation",
                               hasPassword: false, imageUrlString: "")),
                .room(ItemInfo(roomId: 103, name: "Exercitation", preview: "Exercitation: ullamco laboris nisi utr",
                               hasPassword: false, imageUrlString: "")),
                .room(ItemInfo(roomId: 104, name: "Duis", preview: "Duis: aute irure dolor in",
                               hasPassword: false, imageUrlString: ""))
            ],
            .otherRooms: [
                .room(ItemInfo(roomId: 200, name: "Duis", preview: "Duis: aute irure dolor in",
                               hasPassword: false, imageUrlString: "")),
                .room(ItemInfo(roomId: 201, name: "Exercitation", preview: "Exercitation: ullamco laboris nisi utr",
                               hasPassword: false, imageUrlString: "")),
                .room(ItemInfo(roomId: 202, name: "Veniam", preview: "Veniam: quis nostrud exercitation",
                               hasPassword: false, imageUrlString: "")),
                .room(ItemInfo(roomId: 203, name: "Consectetur", preview: "Consectetur: adipiscing elitr",
                               hasPassword: false, imageUrlString: "")),
                .room(ItemInfo(roomId: 204, name: "Lorem", preview: "Lorem: Ipsum dolor",
                               hasPassword: false, imageUrlString: ""))
            ]
        ]

        itemsDataSource = items
    }
    
    func filterByName(searchKey: String) {
        guard !searchKey.isEmpty
        else {
            items = itemsDataSource
            return
        }
        guard let myRooms = itemsDataSource[.myRooms],
              let otherRooms = itemsDataSource[.otherRooms]
        else { return }

        items = [
            .myRooms: myRooms.filter({
                if case .room(let itemInfo) = $0 {
                    return itemInfo.name.lowercased().contains(searchKey.lowercased())
                }
                return false
            }),
            .otherRooms: otherRooms.filter({
                if case .room(let itemInfo) = $0 {
                    return itemInfo.name.lowercased().contains(searchKey.lowercased())
                }
                return false
            })
        ]
    }

    func loadEmptyRooms() async {
        items = [
            .whole: [.noData]
        ]
    }
}
```

```
class WSREChatRoomListViewController: WSREViewController {
    private typealias Section = WSREChatRoomListViewModel.Section
    private typealias Item = WSREChatRoomListViewModel.Item
    private typealias ItemInfo = WSREChatRoomListViewModel.ItemInfo
    private typealias DataSource = UICollectionViewDiffableDataSource<Section, Item>
    private typealias Snapshot = NSDiffableDataSourceSnapshot<Section, Item>
    private var dataSource: DataSource?

    private lazy var layout: UICollectionViewCompositionalLayout = {
        UICollectionViewCompositionalLayout { [weak self] index, _ in
            guard let self, let sections = dataSource?.snapshot().sectionIdentifiers else { fatalError() }

            switch sections[index] {
            case .myRooms: return getMyRoomsSectionLayout()
            case .otherRooms: return getMyRoomsSectionLayout()
            case .whole: return getWholeSectionLayout()
            }
        }
    }()

    private lazy var collectionView: UICollectionView = {
        let view = UICollectionView(frame: .zero, collectionViewLayout: layout)
        view.backgroundView = nil
        view.backgroundColor = .white
        view.refreshControl = refreshControl

        WSRENoDataCollectionViewCell.registerCell(to: view)
        WSREChatRoomListCollectionViewCell.registerCell(to: view)
        WSREChatRoomListHeaderCollectionReusableView.registerView(to: view)
        return view
    }()
    
    let viewModel = WSREChatRoomListViewModel()
    
    // MARK: - View Lifecycle
    
    override func viewWillAppear(_ animated: Bool) {
        super.viewWillAppear(animated)
        
        Task {
            await load()
        }
    }
    
    // MARK: - Setups
    
    override func setupLayout() {
        view.backgroundColor = .accent
        
        addSubviews([
            searchBarView,
            collectionView,
        ])
    }
    
    override func setupBindings() {
        viewModel.$items
            .receive(on: DispatchQueue.main)
            .sink { [weak self] items in
                self?.apply(items)
            }
            .store(in: &cancellables)
    }
    
    // MARK: - Private Methods
    
    private func load() async {
        await viewModel.load()
        //await viewModel.loadEmptyRooms()
    }
    
    // MARK: - Actions
    
    @objc
    private func didPullToRefresh(_ sender: UIRefreshControl) {
        Task { await load() }
        refreshControl.endRefreshing()
    }
}

// MARK: - Collection Layout

extension WSREChatRoomListViewController {
    private func getMyRoomsSectionLayout() -> NSCollectionLayoutSection {
        let unitSize = NSCollectionLayoutSize(widthDimension: .fractionalWidth(1), heightDimension: .estimated(70))
        let item = NSCollectionLayoutItem(layoutSize: unitSize)
        let group = NSCollectionLayoutGroup.vertical(layoutSize: unitSize, subitems: [item])

        let section = NSCollectionLayoutSection(group: group)
        section.boundarySupplementaryItems = [
            NSCollectionLayoutBoundarySupplementaryItem(
                layoutSize: NSCollectionLayoutSize(widthDimension: .fractionalWidth(1), heightDimension: .absolute(50)),
                elementKind: WSREChatRoomListHeaderCollectionReusableView.viewOfKind,
                alignment: .top
            )
        ]
        return section
    }

    private func getWholeSectionLayout() -> NSCollectionLayoutSection {
        let unitSize = NSCollectionLayoutSize(
            widthDimension: .fractionalWidth(1), heightDimension: .fractionalHeight(1)
        )
        let item = NSCollectionLayoutItem(layoutSize: unitSize)
        let group = NSCollectionLayoutGroup.vertical(layoutSize: unitSize, subitems: [item])
        let section = NSCollectionLayoutSection(group: group)
        return section
    }
}

// MARK: - Set View Based on Data

extension WSREChatRoomListViewController {
    private func apply(_ items: [Section: [Item]]) {
        guard !items.isEmpty else { return }

        var snapshot = Snapshot()
        snapshot.appendSections(items.keys.sorted())

        for (section, subitems) in items {
            snapshot.appendItems(subitems, toSection: section)
        }

        if let dataSource {
            dataSource.apply(snapshot, animatingDifferences: true)
        } else {
            dataSource = DataSource(
                collectionView: collectionView,
                cellProvider: { [weak self] collectionView, indexPath, itemIdentifier in
                    switch itemIdentifier {
                    case .room(let info): self?.getRoomCell(at: indexPath, item: info)
                    case .noData: self?.getNoDataCell(at: indexPath)
                    }
                })
            dataSource?.supplementaryViewProvider = { [weak self] in
                switch $1 {
                case WSREChatRoomListHeaderCollectionReusableView.viewOfKind:
                    self?.getHeader(at: $2)
                default:
                    fatalError()
                }
            }
            if #available(iOS 15.0, *) {
                dataSource?.applySnapshotUsingReloadData(snapshot)
            } else {
                dataSource?.apply(snapshot)
            }
        }
    }

    private func getHeader(at indexPath: IndexPath) -> WSREChatRoomListHeaderCollectionReusableView {
        let view = WSREChatRoomListHeaderCollectionReusableView.dequeueView(from: collectionView, for: indexPath)

        switch dataSource?.snapshot().sectionIdentifiers[indexPath.section] {
        case .myRooms: view.title = "MY ROOMS"
        case .otherRooms: view.title = "OTHER ROOMS"
        default: break
        }

        return view
    }

    private func getRoomCell(at indexPath: IndexPath, item: ItemInfo) -> WSREChatRoomListCollectionViewCell {
        let cell = WSREChatRoomListCollectionViewCell.dequeueCell(from: collectionView, for: indexPath)
        cell.name = item.name
        cell.preview = item.hasPassword ? "Private Chat - Password Protected" : item.preview
        cell.tapHandlerAsync = { _ in
            wsrLogger.info(message: "Selected Item: \(item.name)")
        }
        return cell
    }

    private func getNoDataCell(at indexPath: IndexPath) -> WSRENoDataCollectionViewCell {
        WSRENoDataCollectionViewCell.dequeueCell(from: collectionView, for: indexPath)
    }
}
```

## Activity Indicator
