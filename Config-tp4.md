**Named.conf:**

options {
  directory "/var/cache/bind";
  version "not currently available";
  allow-query { any; };
  allow-query-cache { none; };
  recursion no;
};

zone "l2-3.ephec-ti.be." {
  type master;
  file "/etc/bind/2tl2-3.zone";
  allow-transfer { none; };
};


**l2-3.zone:**

$ORIGIN l2-3.ephec-ti.be.
$TTL 86400

; Définition des enregistrements NS (Name Server)
@       IN      SOA     ns.l2-3.ephec-ti.be ephec-ti.be. (
                        2022031801 ; Serial
                        3600       ; Refresh
                        1800       ; Retry
                        604800     ; Expire
                        86400 )    ; Minimum TTL



    IN    NS    ns.l2-3.ephec-ti.be.


; Définition des enregistrements A (IPv4)
ns    IN      A       54.37.13.182
www    IN      A       54.37.13.182
