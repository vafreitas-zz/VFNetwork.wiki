# Testing Endpoints

For your unit tests, you just need to follow example below. or see **Example** project in VFNetwork repository.
<br>
<br>
**Important**. You dont need to import VFNetwork in your test class because your project has VFNetwork added in frameworks.

## Example with MVVM.
```Swift
import XCTest
@testable import VFNetwork_Example

class HomeViewModelTests: XCTestCase {
    
    var viewModel: HomeViewModel! = .init()
    var mock: JSONMockOrchestrator!
    
    override func setUp() {
        super.setUp()
        mock = JSONMockOrchestrator()
        let provider = RequestProvider<HomeAPI>()
        provider.executor.orchestrator = mock
        viewModel.service.provider = provider
    }
    
    override func tearDown() {
        super.tearDown()
        viewModel = nil
        mock = nil
    }
    
    func testJokesSuccess() {
        let expectation = self.expectation(description: "Test jokes with success")
        mock.register(fileNamed: "jokesSuccess")
        viewModel.getJokes { result in
            switch result {
            case let .success(jokes):
                XCTAssertNotNil(jokes)
                expectation.fulfill()
            case .failure:
                XCTFail()
                expectation.fulfill()
            }
        }
        
        waitForExpectations(timeout: 10.0, handler: nil)
    }
    
    func testJokesFailure() {
        let expectation = self.expectation(description: "Test jokes with failure")
        mock.register(fileNamed: "", statusCode: 400)
        viewModel.getJokes { result in
            switch result {
            case .success:
                XCTFail()
                expectation.fulfill()
            case .failure(let error):
                XCTAssertNotNil(error)
                expectation.fulfill()
            }
        }
        
        waitForExpectations(timeout: 10.0, handler: nil)
    }
}
```
