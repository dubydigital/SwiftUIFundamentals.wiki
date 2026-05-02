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
- Download: https://developer.apple.com/sf-symbols/
- SFSymbol usage sample
```
Image(systemName: "sunset.fill")
                    .renderingMode(.original)
                    .resizable()
                    .aspectRatio(contentMode: .fit) // fits image
                    .frame(width: 40, height: 40)
```
* "Optionally, specify color `.foregroundStyle(.white)`"

### Colors
- LinearGradient
```
 LinearGradient(
                gradient: Gradient(colors: [Color.blue, Color("lightBlue")]),
                startPoint: .topLeading,
                endPoint: .bottomTrailing)
            .edgesIgnoringSafeArea(.all)
```
- Create Color Set:
    - Click on Assets.xcassets
    - + new color set 
    - give it a custom name, select Any and Dark appearance
    - Added to a color folder in your xcassets
    - use it like so:  <br>
    `Color("mdGreen")
    .foregroundStyle(Color("mdGreen"))`

## Modifiers
- foregroundSytle: `.foregroundStyle(.white)`
