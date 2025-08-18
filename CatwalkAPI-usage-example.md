```java
package dev.ua.ikeepcalm.catwalk.api;

import dev.ua.ikeepcalm.catwalk.bridge.annotations.BridgeEventHandler;
import dev.ua.ikeepcalm.catwalk.hub.webserver.services.CatWalkWebserverService;
import io.javalin.http.Context;
import io.javalin.openapi.HttpMethod;
import io.javalin.openapi.OpenApi;
import io.javalin.openapi.OpenApiContent;
import io.javalin.openapi.OpenApiResponse;

import java.util.Map;
import java.util.concurrent.CompletableFuture;

/**
 * Example addon demonstrating how to use CatwalkAPI for making HTTP requests
 * with Bearer authorization to external endpoints.
 */
public class CatwalkApiExample {
    
    private final CatWalkWebserverService webserverService;
    
    public CatwalkApiExample(CatWalkWebserverService webserverService) {
        this.webserverService = webserverService;
        
        // Initialize CatwalkAPI with the current Bearer token
        CatwalkAPI.setBearerToken(webserverService.getAuthKey());
    }
    
    @OpenApi(
        path = "/api-example/sync-request",
        methods = HttpMethod.POST,
        summary = "Make a synchronous HTTP request",
        description = "Demonstrates making a synchronous HTTP request using CatwalkAPI",
        requestBody = @io.javalin.openapi.OpenApiRequestBody(
            content = @OpenApiContent(from = RequestExample.class)
        ),
        responses = {
            @OpenApiResponse(status = "200", content = @OpenApiContent(from = ApiResponse.class)),
            @OpenApiResponse(status = "400", description = "Bad Request"),
            @OpenApiResponse(status = "500", description = "Internal Server Error")
        },
        tags = {"API Example"}
    )
    @BridgeEventHandler(
        description = "Make a synchronous HTTP request using CatwalkAPI",
        requiresAuth = true,
        logRequests = true
    )
    public void makeSyncRequest(Context ctx) {
        try {
            RequestExample request = ctx.bodyAsClass(RequestExample.class);
            
            ApiResponse response;
            switch (request.method().toUpperCase()) {
                case "GET":
                    response = CatwalkAPI.sendGet(request.url(), request.headers());
                    break;
                case "POST":
                    response = CatwalkAPI.sendPost(request.url(), request.body(), request.headers());
                    break;
                case "PUT":
                    response = CatwalkAPI.sendPut(request.url(), request.body(), request.headers());
                    break;
                case "DELETE":
                    response = CatwalkAPI.sendDelete(request.url(), request.headers());
                    break;
                default:
                    response = CatwalkAPI.sendRequest(request.url(), request.method(), request.body(), request.headers());
            }
            
            ctx.json(response);
            
        } catch (Exception e) {
            ctx.status(400).json(Map.of("error", "Invalid request", "message", e.getMessage()));
        }
    }
    
    @OpenApi(
        path = "/api-example/async-request",
        methods = HttpMethod.POST,
        summary = "Make an asynchronous HTTP request",
        description = "Demonstrates making an asynchronous HTTP request using CatwalkAPI",
        requestBody = @io.javalin.openapi.OpenApiRequestBody(
            content = @OpenApiContent(from = RequestExample.class)
        ),
        responses = {
            @OpenApiResponse(status = "200", content = @OpenApiContent(from = ApiResponse.class)),
            @OpenApiResponse(status = "400", description = "Bad Request"),
            @OpenApiResponse(status = "500", description = "Internal Server Error")
        },
        tags = {"API Example"}
    )
    @BridgeEventHandler(
        description = "Make an asynchronous HTTP request using CatwalkAPI",
        requiresAuth = true,
        logRequests = true
    )
    public void makeAsyncRequest(Context ctx) {
        try {
            RequestExample request = ctx.bodyAsClass(RequestExample.class);
            
            CompletableFuture<ApiResponse> futureResponse;
            switch (request.method().toUpperCase()) {
                case "GET":
                    futureResponse = CatwalkAPI.sendGetAsync(request.url());
                    break;
                case "POST":
                    futureResponse = CatwalkAPI.sendPostAsync(request.url(), request.body());
                    break;
                default:
                    futureResponse = CatwalkAPI.sendRequestAsync(request.url(), request.method(), request.body(), request.headers());
            }
            
            // Handle the async response
            futureResponse.thenAccept(response -> {
                // In a real scenario, you might want to store this response or trigger an event
                // For this example, we'll just log it
                System.out.println("Async response received: " + response);
            });
            
            ctx.json(Map.of("message", "Async request initiated", "status", "pending"));
            
        } catch (Exception e) {
            ctx.status(400).json(Map.of("error", "Invalid request", "message", e.getMessage()));
        }
    }
    
    @OpenApi(
        path = "/api-example/simple-get",
        methods = HttpMethod.GET,
        summary = "Make a simple GET request",
        description = "Demonstrates making a simple GET request to httpbin.org",
        responses = {
            @OpenApiResponse(status = "200", content = @OpenApiContent(from = ApiResponse.class)),
            @OpenApiResponse(status = "500", description = "Internal Server Error")
        },
        tags = {"API Example"}
    )
    @BridgeEventHandler(
        description = "Make a simple GET request demonstration",
        requiresAuth = true
    )
    public void makeSimpleGet(Context ctx) {
        try {
            // Make a simple GET request to httpbin.org (a testing service)
            ApiResponse response = CatwalkAPI.sendGet("https://httpbin.org/get");
            ctx.json(response);
            
        } catch (Exception e) {
            ctx.status(500).json(Map.of("error", "Request failed", "message", e.getMessage()));
        }
    }
    
    /**
     * Example request structure for the API endpoints
     */
    public record RequestExample(
        String url,
        String method,
        String body,
        Map<String, String> headers
    ) {
        public RequestExample {
            if (headers == null) {
                headers = Map.of();
            }
        }
    }
}
```