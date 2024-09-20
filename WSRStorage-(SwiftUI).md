Requires to `import WSRStorage` before using it.

## @WSRUserDefaultCodable

```
struct WSREStorageView: View {
    @WSRUserDefaultCodable("user") private var user: WSREUserModel?
    
    let viewModel = WSREStorageViewModel()
    
    var body: some View {
        VStack(spacing: 40) {
            Button(user?.description ?? "NO-DEFAULT-DESCRIPTION") {
                user = WSREUserModel(name: "RICKY", age: 100)
            }
            WSRECodableBindedView(user: $user)
        }
    }
}
```

```
struct WSRECodableBindedView: View {
    @Binding var user: WSREUserModel?
    
    var body: some View {
        VStack {
            Text("Binded View (Nick)")
            Button(user?.description ?? "NO-DEFAULT-DESCRIPTION") {
                user = WSREUserModel(name: "NICK", age: 123)
            }
        }
    }
}
```

## @WSRUserDefaultsReadOnly

```
@WSRUserDefaultsReadOnly("name", defaultValue: "Default Name 2") private var nameGetter: String
```