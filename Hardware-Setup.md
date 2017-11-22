# Continuous Integration
* Backend
    * Dev             :18000
    * Prod            :18001

# Staging Machines
* Common IP: 130.240.5.119
    * Tester SSH:     :2222
    * Tester-server   :9100
    * Backend SSH:    :2223
    * Backend-server  :8000
    * Frontend SSh:   :2224
    * Frontend-server :4200
    * Jenkins SSH     :2225

# MongoDB
* Common IP: 130.240.5.132
    * Host SSH:       :22
    * Mongo SSH:      :2222 
    * MongoDB-dev:    :27018
    * MongoDB-prod:   :27019
    
# Load Balancer
* Common IP: 130.240.5.118
    * Tester Proxy: 9100

# Forwarded Ports
* Staging
    * :8000
    * :8080
* Load balancer
    * :80