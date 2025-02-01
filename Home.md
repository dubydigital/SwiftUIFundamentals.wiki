Slice
```
struct DismissButtonView: View {    
    @Binding var isShowingPoppedView: Bool    
    var body: some View {
        HStack() {
            Spacer()
            Button {
                isShowingPoppedView = false
            } label: {
                Image(systemName: "xmark")
                    .foregroundColor(Color(.label))
                    .imageScale(.large)
                    .frame(width: 44, height: 44)
            }
           .padding()
        }
    }
}
```

kimbo