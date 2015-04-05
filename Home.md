# SimpleHTTPServer
This plugin provides a simple API that allows you to create your own web services running directly in your spigot server.

## Features
* Customizable external address visible to all other plugins
* Customizable server port
* Simple API that allows you to register your own web services
* Per service uri support
* Supports http status codes
* Supports headers (including content type)
* All data transfer is done using HTTP protocol (no HTTPS support at the moment)

## The API
### SimpleHTTPServerMain class
This is the main plugin class. You can get the instance of this class using the static **getInstance()** (Or any other method that you prefer).

    public class SimpleHTTPServerMain extends JavaPlugin {
        public static SimpleHTTPServerMain getInstance();
        public IApi getAPI();
    }

### IApi interface
This is the main API interface. Use it to gain access to the external server address and the server control interface.

    public interface IApi {
        /**
         * The instance of the http server
         * @return 
         */
        public IHttpServer getServer();
        
        /**
         * The server external address
         * @return 
         */
        public String getExternalAddress();
    }

### IHttpServer interface
This interface allows you to control the http server. You can use it to start/stop the server and to register/unregister your own web service.

    public interface IHttpServer {
        /**
         * Start the server
         * @param port
         * @return 
         */
        boolean startServer(int port);
    
        /**
         * Restart the server
         * @param port
         * @return 
         */
        boolean restart(int port);
    
        /**
         * Stop the server
         * @return 
         */
        boolean stopServer();
          
        /**
         * Register a context service
         * @param service
         * @param context 
         */
        void registerService(String context, IService service);
    
        /**
         * Unregister a context service
         * @param context
         */
        void unregisterService(String context);
    }

#### Register a service
To register a custom web service you need to obtain an instance of **IHttpServer** and then call the **registerService**. 

    void registerService(String context, IService service);
    context - the uri for your custom service
    service - class implementing your custom service.

### IService interface
This interface allows you to implement your custom service. All services running on a custom thread and do not interfere with the server main thread. On the other hand if you need access to server specific information you need to perform a thread switch using BukkitScheduler.
You can find a simple web service [here](https://github.com/SBPrime/SimpleHTTPServer/blob/master/SimpleHTTPServer/src/org/primesoft/simplehttpserver/services/DefaultService.java).

    public interface IService {
        public void handle(IHttpRequest request) throws IOException;
    }

### IHttpRequest interface
This is the http request/response send to the web service class. It allows you to get all the information about the request (uri, headers, post data) and send proper response (headers, data).

    public interface IHttpRequest {
        /**
         * The uri that was requested (including any get data)
         */
        public URI getUri();

        /**
         * The HTTP method used to access the service (GET, PUT, POST, etc.)
         */
        public String getMethod();
    
        /**
         * The request header
         */
        public IHeaders getRequestHeader();

        /**
         * The response header
         */
        public IHeaders getResponseHeader();
    
        /**
         * The request body (post data)
         */
        public InputStream getRequestBody();

        /**
         * The response body
         */
        public OutputStream getResponseBody();
    
        /**
         * Use this function to set the http response code and the response size
         */
        public void sendResponse(int httpCode, int bodySize) throws IOException;
    }

### IHeaders interface
This interface allows you to access the HTTP headers (for request and response). Using it you can set the http response type.

    public interface IHeaders {
        /**
         * Get list of all defined headers
         */
        public String[] getHeaderNames();
    
        /**
         * Get a value for header (cass sensitive)
         */
        public List<String> get(String headerName);
    
        /**
         * Remove a header entry (cass sensitive)
         */
        public void remove(String headerName);
    
        /**
         * Add or modiffy a header entry
         */
        public void add(String headerName, List<String> value);
    
        /**
         * Add or modiffy a header entry
         */
        public void add(String headerName, String value);
    }

### HttpStatusCodes class
This class contains list of most commonly used HTTP status codes.

##Configuration file
    SimpleHTTP:
    #Server listening port
    port: 8080
    #Server address visible from the internet
    externalAddress: http://my.epic.host.com:8080/
    #Register the default context ("/")
    registerDefault: true

##Donate
**Programmer:** "an organism that turns caffeine and pizza into software". 

If you like you can buy me a pizza ;)

[![Donate](https://www.paypalobjects.com/en_US/i/btn/btn_donate_LG.gif)](https://www.paypal.com/cgi-bin/webscr?business=SB_Prime%40poczta.onet.pl&cmd=_donations&lc=US&item_name=SimpleHTTPServer&bn=PP-DonationsBF%3Abtn_donateCC_LG.gif%3ANonHosted&rm=1&no_shipping=1&currency_code=USD)