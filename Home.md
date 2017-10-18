# Logging in your Symfony application

Config:

    monolog:
        handlers:
            main:
                type: error_log
                level: debug
                channels: [!event]

Example output:

    app_1       | [18-Oct-2017 19:54:42 UTC] [2017-10-18 19:54:42] request.ERROR: Uncaught PHP Exception Symfony\Component\HttpKernel\Exception\NotFoundHttpException: "No route found for "GET /"" at /app/vendor/symfony/symfony/src/Symfony/Component/HttpKernel/EventListener/RouterListener.php line 176 {"exception":"[object] (Symfony\\Component\\HttpKernel\\Exception\\NotFoundHttpException(code: 0): No route found for \"GET /\" at /app/vendor/symfony/symfony/src/Symfony/Component/HttpKernel/EventListener/RouterListener.php:176, Symfony\\Component\\Routing\\Exception\\ResourceNotFoundException(code: 0):  at /var/app/cache/dev/appDevDebugProjectContainerUrlMatcher.php:210)"} []
    nginx_1     | 172.18.0.1 - - [18/Oct/2017:19:54:43 +0000] "GET / HTTP/1.1" 404 127863 "-" "Mozilla/5.0 (Macintosh; Intel Mac OS X 10.12; rv:56.0) Gecko/20100101 Firefox/56.0" "-"
    app_1       | 172.18.0.4 -  18/Oct/2017:19:54:42 +0000 "GET app_dev.php" 404
    app_1       | [18-Oct-2017 19:54:43 UTC] [2017-10-18 19:54:43] request.ERROR: Uncaught PHP Exception Symfony\Component\HttpKernel\Exception\NotFoundHttpException: "No route found for "GET /bundles/framework/css/exception.css" (from "http://localhost:8080/")" at /app/vendor/symfony/symfony/src/Symfony/Component/HttpKernel/EventListener/RouterListener.php line 176 {"exception":"[object] (Symfony\\Component\\HttpKernel\\Exception\\NotFoundHttpException(code: 0): No route found for \"GET /bundles/framework/css/exception.css\" (from \"http://localhost:8080/\") at /app/vendor/symfony/symfony/src/Symfony/Component/HttpKernel/EventListener/RouterListener.php:176, Symfony\\Component\\Routing\\Exception\\ResourceNotFoundException(code: 0):  at /var/app/cache/dev/appDevDebugProjectContainerUrlMatcher.php:210)"} []
    app_1       | [18-Oct-2017 19:54:43 UTC] [2017-10-18 19:54:43] request.ERROR: Uncaught PHP Exception Symfony\Component\HttpKernel\Exception\NotFoundHttpException: "No route found for "GET /bundles/framework/css/body.css" (from "http://localhost:8080/")" at /app/vendor/symfony/symfony/src/Symfony/Component/HttpKernel/EventListener/RouterListener.php line 176 {"exception":"[object] (Symfony\\Component\\HttpKernel\\Exception\\NotFoundHttpException(code: 0): No route found for \"GET /bundles/framework/css/body.css\" (from \"http://localhost:8080/\") at /app/vendor/symfony/symfony/src/Symfony/Component/HttpKernel/EventListener/RouterListener.php:176, Symfony\\Component\\Routing\\Exception\\ResourceNotFoundException(code: 0):  at /var/app/cache/dev/appDevDebugProjectContainerUrlMatcher.php:210)"} []
    app_1       | [18-Oct-2017 19:54:43 UTC] [2017-10-18 19:54:43] request.ERROR: Uncaught PHP Exception Symfony\Component\HttpKernel\Exception\NotFoundHttpException: "No route found for "GET /bundles/framework/css/structure.css" (from "http://localhost:8080/")" at /app/vendor/symfony/symfony/src/Symfony/Component/HttpKernel/EventListener/RouterListener.php line 176 {"exception":"[object] (Symfony\\Component\\HttpKernel\\Exception\\NotFoundHttpException(code: 0): No route found for \"GET /bundles/framework/css/structure.css\" (from \"http://localhost:8080/\") at /app/vendor/symfony/symfony/src/Symfony/Component/HttpKernel/EventListener/RouterListener.php:176, Symfony\\Component\\Routing\\Exception\\ResourceNotFoundException(code: 0):  at /var/app/cache/dev/appDevDebugProjectContainerUrlMatcher.php:210)"} []
    nginx_1     | 172.18.0.1 - - [18/Oct/2017:19:54:43 +0000] "GET /bundles/framework/css/exception.css HTTP/1.1" 404 128318 "http://localhost:8080/" "Mozilla/5.0 (Macintosh; Intel Mac OS X 10.12; rv:56.0) Gecko/20100101 Firefox/56.0" "-"
    app_1       | 172.18.0.4 -  18/Oct/2017:19:54:43 +0000 "GET app_dev.php" 404
    nginx_1     | 172.18.0.1 - - [18/Oct/2017:19:54:43 +0000] "GET /bundles/framework/css/body.css HTTP/1.1" 404 128291 "http://localhost:8080/" "Mozilla/5.0 (Macintosh; Intel Mac OS X 10.12; rv:56.0) Gecko/20100101 Firefox/56.0" "-"
    app_1       | 172.18.0.4 -  18/Oct/2017:19:54:43 +0000 "GET app_dev.php" 404
    nginx_1     | 172.18.0.1 - - [18/Oct/2017:19:54:43 +0000] "GET /bundles/framework/css/structure.css HTTP/1.1" 404 128318 "http://localhost:8080/" "Mozilla/5.0 (Macintosh; Intel Mac OS X 10.12; rv:56.0) Gecko/20100101 Firefox/56.0" "-"
    app_1       | 172.18.0.4 -  18/Oct/2017:19:54:43 +0000 "GET app_dev.php" 404
    app_1       | [18-Oct-2017 19:54:44 UTC] [2017-10-18 19:54:44] request.INFO: Matched route "_wdt". {"route_parameters":{"_controller":"web_profiler.controller.profiler:toolbarAction","token":"b59652","_route":"_wdt"},"request_uri":"http://localhost:8080/_wdt/b59652"} []
    nginx_1     | 172.18.0.1 - - [18/Oct/2017:19:54:48 +0000] "GET /_wdt/b59652 HTTP/1.1" 200 27467 "http://localhost:8080/" "Mozilla/5.0 (Macintosh; Intel Mac OS X 10.12; rv:56.0) Gecko/20100101 Firefox/56.0" "-"
    app_1       | 172.18.0.4 -  18/Oct/2017:19:54:43 +0000 "GET app_dev.php" 200
