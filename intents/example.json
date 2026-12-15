{
  "version": 1,
  "ip_version": 6,

  "bgp_policies": {
    "local_pref": { "customer": 200, "peer": 150, "provider": 100 },
    "community_values": { "customer": 100, "peer": 200, "provider": 300 }
  },

  "inter_as_addressing": {
    "links_pool": "2001:fff::/48"
  },

  "autonomous_systems": [
    {
      "asn": 111,
      "name": "Client",
      "igp": { "protocol": "ospf", "process_id": 1, "area": 0 },
      "addressing": {
        "links_pool": "2001:111:1::/48",
        "loopback_pool": "2001:111:ff::/64"
      },
      "routers": [ { "name": "R1" }, { "name": "R2" }, { "name": "R3" } ]
    },
    {
      "asn": 112,
      "name": "Provider",
      "igp": { "protocol": "ospf", "process_id": 1, "area": 0 },
      "addressing": {
        "links_pool": "2001:112:1::/48",
        "loopback_pool": "2001:112:ff::/64"
      },
      "routers": [ { "name": "R4" }, { "name": "R5" }, { "name": "R6" } ]
    }
  ],

  "links": [
    { "a": { "router": "R1", "interface": "GigabitEthernet1/0" }, "b": { "router": "R2", "interface": "GigabitEthernet1/0" }, "ospf_cost": 100 },
    { "a": { "router": "R1", "interface": "GigabitEthernet2/0" }, "b": { "router": "R3", "interface": "GigabitEthernet1/0" } },
    { "a": { "router": "R2", "interface": "GigabitEthernet2/0" }, "b": { "router": "R3", "interface": "GigabitEthernet2/0" } },

    { "a": { "router": "R2", "interface": "GigabitEthernet3/0" }, "b": { "router": "R4", "interface": "GigabitEthernet3/0" } },
    { "a": { "router": "R3", "interface": "GigabitEthernet3/0" }, "b": { "router": "R5", "interface": "GigabitEthernet3/0" } },

    { "a": { "router": "R4", "interface": "GigabitEthernet1/0" }, "b": { "router": "R5", "interface": "GigabitEthernet1/0" } },
    { "a": { "router": "R4", "interface": "GigabitEthernet2/0" }, "b": { "router": "R6", "interface": "GigabitEthernet1/0" } },
    { "a": { "router": "R5", "interface": "GigabitEthernet2/0" }, "b": { "router": "R6", "interface": "GigabitEthernet2/0" } }
  ],

  "as_relationships": [
    { "type": "transit", "provider": 112, "customer": 111 }
  ]
}
