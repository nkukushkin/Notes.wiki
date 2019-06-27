```swift
protocol Operation : class {

    func run(completion: @escaping () -> ())

}
```

```swift
extension Operation {
    
    // self:   |---->|---->|---->|---->|---->
    // result: |---------------------------->
    //
    func `repeat`(_ times: Int) -> Operation

}
```

```swift
extension Operation {

    // op#1:   |---->
    // op#2:   |-------->
    // op#3:   |------>
    // result: |-------->
    //
    static func combine(_ operations: [Operation]) -> Operation

}
```

## Extra for `repeat`

```swift
extension Operation {
    
    func repeat(_ times: Int) -> Operation {
        return RepeatOperation(operation: self, times: times)
    }

}

class RepeatOperation : Operation {
    
    init(operation: Operation, times: Int) {
        ...
    }

    func run(completion: @escaping () -> ()) {
        ...
    }

}

class LogOperation : Operation {
    func run(completion: @escaping () -> ()) {
        print("message")
        completion()
    }
}

let operation = LogOperation()

operation.repeat(5).run {
    print("completed")
}

// message message message message message completed
```

## Extra for `combine`

```swift
extension Operation {

    static func combine(_ operation: [Operation]) -> Operation {
        return CombineOperation(operations: operation)
    }

}

class CombineOperation : Operation {
    
    init(operation: [Operation]) {
        ...
    }

    func run(completion: @escaping () -> ()) {
        ...
    }

}
```

## Other operators

```swift
extension Operation {
    
    func share() -> Operation

    func runOn(_ queue: DispatchQueue) -> Operation

    func completeOn(_ queue: DispatchQueue) -> Operation

}
```

## Implementation for `repeat`

```swift
class RepeatableOperation : Operation {
    
    private let operation: Operation
    private let repeatTimes: Int
    
    init(operation: Operation, repeatTimes: Int) {
        self.operation = operation
        self.repeatTimes = repeatTimes
    }

    func run(completion: @escaping () -> ()) {
        self.innerRun(completion, repeatTime: 0)
    }
    
    private func innerRun(_ completion: @escaping () -> (), repeatTime: Int) {
        guard repeatTime < self.repeatTimes else {
            completion()
            return
        }
        
        self.operation.run { [weak self] in
            self?.innerRun(completion, repeatTime: repeatTime + 1)
        }
    }
    
}
```

## Implementation for `share`

```swift
class ShareOperation : Operation {

    let innerOperation: Operation

    private var completionClosures: [() -> ()]

    private let lock: Lock = Lock()
    
    init(operation: Operation) {
        self.innerOperation = operation
    }

    func run(completion: @escaping () -> ()) {
        let shouldRunInnerOperation = self.lock.sync {
            self.completionClosures.count == 1
            self.completionClosures.append(completion)
        }
        
        if shouldRunInnerOperation {
            self.innerOperation.run {
                let completionClosures = self.lock.sync {
                    let completionClosures = self.completionClosures
                    self.completionClosures = []
                    return completionClosures
                }
                
                for completion in self.completionClosures {
                    completion()
                }
            }
        }
    }

}
```

## Ready to go snippets

```swift
protocol Operation : class {

    func run(completion: @escaping () -> ())

}

extension Operation {
    
    // self:   |---->|---->|---->|---->|---->
    // result: |---------------------------->
    //
    func `repeat`(_ times: Int) -> Operation {
        // Implement this extension method
    }

}

class LogOperation : Operation {
    
    func run(completion: @escaping () -> ()) {
        print("message")
        completion()
    }
    
}

let operation = LogOperation()

operation.repeat(3).run {
    print("completed")
}

// message -> message -> message -> completed
```