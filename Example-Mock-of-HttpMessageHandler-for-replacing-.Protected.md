In Moq, you could use .Protected to mock protected members. Here is a helper method for unit testing that uses .Protected and the equivalent Helper Class that was written to avoid using Moq.

A helper method written for Moq that returns an HttpClient where the HttpMessageHandler is mocked to return a specific message and status code in unit testing an API.

### Using Moq:
```csharp
using Moq;
using Moq.Protected;
using System;
using System.Net;
using System.Net.Http;
using System.Threading;
using System.Threading.Tasks;

namespace MoqToNSubstitute.Tests.Helpers
{
    public static class HttpClientMock
    {
        /// <summary>
        /// Helper method to create the HttpClient based on a mocked HttpMessageHandler
        /// </summary>
        /// <param name="methodOrPropertyName">For Http requests this is SendAsync</param>
        /// <param name="statusCode">Http response code</param>
        /// <param name="stringContent">Http results as a string</param>
        /// <returns>The real Http client</returns>
        public static HttpClient CreateHttpClientWithMockHandler(string methodOrPropertyName, HttpStatusCode statusCode, string stringContent)
        {
            // create a mock of the HttpMessageHandler
            var handlerMock = new Mock<HttpMessageHandler>(MockBehavior.Strict);
            handlerMock
                .Protected()
                // Setup the PROTECTED method to mock
                .Setup<Task<HttpResponseMessage>>(
                    methodOrPropertyName,
                    ItExpr.IsAny<HttpRequestMessage>(),
                    ItExpr.IsAny<CancellationToken>()
                )
                // prepare the expected response of the mocked http call
                .ReturnsAsync(new HttpResponseMessage()
                {
                    StatusCode = statusCode,
                    Content = new StringContent(stringContent)
                });

            // use real http client with mocked handler here
            return new HttpClient(handlerMock.Object)
            {
                BaseAddress = new Uri("http://test.com/"),
            };
        }
    }
}
```

### Without Moq:
```csharp
using System.Net;

namespace MoqToNSubstitute.Tests.Helpers
{
    internal class MockHttpMessageHandler : HttpMessageHandler
    {
        private readonly string _response;
        private readonly HttpStatusCode _statusCode;

        public string? Content { get; private set; }
        public int NumberOfCalls { get; private set; }

        public MockHttpMessageHandler(string response, HttpStatusCode statusCode)
        {
            _response = response;
            _statusCode = statusCode;
        }

        protected override async Task<HttpResponseMessage> SendAsync(HttpRequestMessage request, CancellationToken cancellationToken)
        {
            NumberOfCalls++;
            if (request.Content != null) // Could be a GET-request without a body
            {
                Content = await request.Content.ReadAsStringAsync(cancellationToken);
            }
            return new HttpResponseMessage
            {
                StatusCode = _statusCode,
                Content = new StringContent(_response)
            };
        }
    }
}
```

To "mock" the HttpClient, you would simply create an instance of the MockHttpMessageHandler and pass the status and message:
```csharp
var httpClient = new HttpClient(new MockHttpMessageHandler("{ \"response\": \"success!\" }", HttpStatusCode.OK));
```