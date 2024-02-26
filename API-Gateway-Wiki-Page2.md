## 3.How it can be implemented for routing

* Think of API Gateway as a traffic cop for our API requests. It sits between our clients (like web browsers, mobile apps, or other services) and
  backend services. Its job is to receive incoming requests and send them to the appropriate backend service based on predefined rules.

### Here's how routing works:

1. Receive Request: When a client sends a request to your API, it first hits the API Gateway.

1. Inspect the Request: API Gateway looks at the incoming request to determine where it should go. It does this by checking the request's path, HTTP 
                        method, headers, or query parameters.

1. Match the Route: Based on the inspection, API Gateway matches the request to a predefined route. A route is basically a set of conditions that define 
                    which backend service should handle a particular request.

1. Forward the Request: Once the route is matched, API Gateway forwards the request to the backend service associated with that route.

1. Receive Response: The backend service processes the request and sends a response back to API Gateway.

1. Return Response to Client: Finally, API Gateway receives the response from the backend service and forwards it back to the client that made the 
                              initial request.

## 4. GitHub Link : https://github.com/samruddhipatil12/api-gateway