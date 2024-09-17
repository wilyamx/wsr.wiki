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

## Observable Object

View Model

```
final class SNGWeatherViewModel {
    var isLoading: WSRObservableObject<Bool> = WSRObservableObject(false)
    var error: WSRObservableObject<String> = WSRObservableObject("")
    
    var weatherDetails: WSRObservableObject<SNGWeatherDisplayModel> = WSRObservableObject(SNGWeatherDisplayModel())

    func getWeather(from city: String) async {
        self.isLoading.value = true
        
        do {
            let details = try await WSRApiService().getWeather(from: city.lowercased())
            
            self.isLoading.value = false
            self.error.value = ""
            
            weatherDetails.value = SNGWeatherDisplayModel(
                description: details.data.descriptions.description,
                temperature: Int(details.data.temperature),
                image: details.data.descriptions.main.capitalized.replacingOccurrences(of: " ", with: "")
            )
        }
        catch(let error) {
            if let error = error as? WSRApiError {
                if error.description == WSRApiError.badRequest.description {
                    self.isLoading.value = false
                    self.error.value = SNGErrorAlertType.badRequest.rawValue
                }
                else {
                    self.isLoading.value = false
                    self.error.value = SNGErrorAlertType.somethingWentWrong.rawValue
                }
            }
            else {
                self.isLoading.value = false
                self.error.value = SNGErrorAlertType.domain.rawValue
            }
        }
    }
}
```

View Controller

```
class SNGWeatherViewController: SNGViewController {
    let viewModel = SNGWeatherViewModel()

    // MARK: - View Controller Lifecycle
    
    override func viewDidLoad() {
        super.viewDidLoad()
        setupView()
        
        setupBinders()
        initializeData()
    }

    // MARK: - View Models
    
    private func setupBinders() {
        viewModel.isLoading.bind { [weak self] value in
            DispatchQueue.main.async {
                ...
            }
        }
        
        viewModel.error.bind { [weak self] value in
            DispatchQueue.main.async {
                ...
            }
        }
        
        viewModel.weatherDetails.bind { [weak self] value in
            guard let description = value.description,
                  let temperature = value.temperature,
                  let image = value.image else { return }
                    
            DispatchQueue.main.async {
                ...
            }
        }
    }
}
```