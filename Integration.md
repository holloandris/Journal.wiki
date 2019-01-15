## Cocoapods

Update your Podfile similarly:

```ruby
platform :ios, '10.0'

# You need to set target when you use CocoaPods 1.0.0 or later.
target 'SampleTarget' do
  use_frameworks!
  pod 'Journal'
end
```

## Carthage

Add to your Cartfile:

```
github "holloandris/Journal"
```