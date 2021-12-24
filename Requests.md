# GET

To configure a route with the get method just configure your httpMethod with **.get** and task with **.request**.

```Swift 
enum HomeAPI {
    case home
}

extension HomeAPI: APIBuilder {
    
    var path: URLPath {
        switch self {
        case .home:
            return .plain("jokes/random")
        }
    }
    
    var httpMethod: HTTPMethods {
        switch self {
        case .home:
            return .get // Define method GET
        }
    }
    
    var headers: HTTPHeader {
        .empty
    }
    
    var task: HTTPTask {
        switch self {
        case .home:
            return .request // This performs a request without a body
        }
    }
}
```

# POST

To configure a route with the post method just configure your httpMethod with **.post** and task with **.requestEncoder** with protocol **VCodable** or other type of task.

For POST request you can choose differente tasks, For example.

### Type of Tasks.

```Swift 
.requestBody([
     "name": "Victor",
     "lastname": "Freitas"
]) // Body

.requestEncoder(model) // Body
.requestURLParameters(urlParameters: ["transactionId": "ID"]) // Query String
.requestParameters(bodyParameters: ["name": "Victor"], urlParameters: ["transactionId": "ID"]) // Body with Query String.
```

### VCodable Model Example.

```Swift
struct ExampleModel: VCodable {
    var name: String
    var lastname: String
}
```

### POST Example

```Swift
enum HomeAPI {
    case home(ExampleModel)
}

extension HomeAPI: APIBuilder {
    
    var path: URLPath {
        switch self {
        case .home:
            return .plain("jokes/random")
        }
    }
    
    var httpMethod: HTTPMethods {
        switch self {
        case .home:
            return .post // Define method POST
        }
    }
    
    var headers: HTTPHeader {
        .bearer("yourToken")
    }
    
    var task: HTTPTask {
        switch self {
        case let .home(model):
            return .requestEncoder(model) // This performs a request with a body conforms protocol VCodable.
        }
    }
}
```