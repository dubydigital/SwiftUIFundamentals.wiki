# Foundational

## ViewBuilders 
- @ViewBuilder basically the open and close { } i.e. 
`ZStack {  }` <br>
`@ViewBuilder content: () -> Content`
- Simple sample in action: 
```
ZStack {
    GroceryItremList(...)
        .onAppear(...)
        .sheet(isPresented: $isShowingItemDetail) {...}
        .alert(item: $viewModel.alertItem) {...}

        if viewModel.isLoading{
            LoadingView()
        } else if viewModel.categoryItems.isEmpty {
            EmptyState(message: "There are no items in this...)
        }
}
```

## Struct
ℹ️ \*Structs always get created and deleted, is more light weight \*


## ViewTrees