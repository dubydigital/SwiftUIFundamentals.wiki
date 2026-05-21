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
- @ObservedObject
- @EnvironmentObject


## Breakdowns
### @State 
`@State private var isNight = false`

### @Binding
```
struct BackgroundView: View {
    @Binding var isNight: Bool
    var body: some View {
        LinearGradient(
            gradient: Gradient(colors: [isNight ? .black : .blue, isNight ? .gray : Color("lightBlue")]),
            startPoint: .topLeading,
            endPoint: .bottomTrailing)
        .edgesIgnoringSafeArea(.all)
    }
}
// used like...
struct ContentView: View {
    @State private var isNight = false
        var body: some View {
            ZStack {
                BackgroundView(isNight: $isNight)
            ...
```

### ContentView:  
ℹ️ \*Views are Structs, use @State to give them state, Views get destroyed and build\*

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
- ZStack  <br>
    ⚠️ zstacks should have no more than 10 views including spacer()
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
- Alternate Gradient
```
 // Alternate Gradient
        ContainerRelativeShape()
            .fill(isNight ? Color.black.gradient : Color.blue.gradient)
            .ignoresSafeArea()
```

- Create Color Set:
    - Click on Assets.xcassets
    - + new color set 
    - give it a custom name, select Any and Dark appearance
    - Added to a color folder in your xcassets
    - use it like so:  <br>
    `Color("mdGreen")
    .foregroundStyle(Color("mdGreen"))`

- symbolRendiringMode
    - .hierarchical
        `.foregroundStyle(.green)`
    - .palette
        `.foregroundStyle(.pink, .orang, .green)`


## Modifiers
ℹ️ \*Some Elements have specific modifiers, i.e. Text().bold\*

- Order of modifiers
```
Text(title)
    .frame(width: 280, height: 50)
    .background(backgroundColor)
    .foregroundColor(textColor)
    .font(.systerm(size: 20, weight: .bold))
    .cornerRadius(10)
```
// View Modifiers 
- .onAppear()


- padding
- foregroundSytle: .foregroundStyle(.white)
```
Image(systemName: imageName)
                .renderingMode(.original) // Renders original color
                .resizable() // Resizable to frame
                .aspectRatio(contentMode: .fit)  // makes it fit within a frame.
                .frame(width: 40, height: 40) 
                .foregroundColor(.white) // additional color

// .ignoreSafeArea sample
var body: some View {
    LinearGradient(
            gradient: Gradient(colors: [isNight ? .black : .blue, isNight ? .gray : Color("lightBlue")]),
            startPoint: .topLeading,
            endPoint: .bottomTrailing)
        .ignoresSafeArea()
}
```

## ViewBuilders 
