# SwiftUI Basics

## Fundemental Concepts
SwiftUI basic concepts. 
 

### Imperative (UIKit)
- You tell the UI how to update step-by-step
- Example: “Create button → set title → update color when tapped”


### Declararive
- You describe what the UI should look like for a given state
 Example: “If isSelected = true, button is blue” → SwiftUI handles updates automatically


### Foundational concepts:
- @State
- @Binding
- @StateObject
- @OBservedObject
- @EnvironmentObject

## Breakdowns
### ContentView:  
Contains `body: some View`
    
### Stacks:  
- VStack
    ```
    VStack {
        Text("Hello There.")
            .padding()
        Button(action: myAction) {
            // Content
        }
    }
    ```

- HSTack
- ZStack 
- Spacer <br>
Adds a spacer that can push view elements in a stack. 

### SFSymbols
- SFSymbol usage sample
```
Image(systemName: "sunset.fill")
                    .renderingMode(.original)
                    .resizable()
                    .aspectRatio(contentMode: .fit)
                    .frame(width: 40, height: 40)
```

### Colors
- LinearGradient
```
 LinearGradient(
                gradient: Gradient(colors: [Color.blue, Color("lightBlue")]),
                startPoint: .topLeading,
                endPoint: .bottomTrailing)
            .edgesIgnoringSafeArea(.all)
```

From the halls of montezuma to the  shores of 
tripolh 