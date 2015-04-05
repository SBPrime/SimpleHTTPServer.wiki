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

