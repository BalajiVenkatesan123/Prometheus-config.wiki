install prometheus plugin in jenkins. restart is required for promethemus to take effect.

`sudo service jenkins restart`

open prometheus.yml in a editor

`sudo nano /usr/local/bin/prometheus/prometheus.yml`

add the following data to end of the file

`-job_name: "jenkins"`
   `metrics_path: "/prometheus"`
   `static_configs:`
   `- targets: ["your_hostip:your_portno"]`

save it and restart prometheus

`sudo service prometheus restart`

now refresh the page and you the see the jenkins endpoint connected to prometheus.

!!!!!!