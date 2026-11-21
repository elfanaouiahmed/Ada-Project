# IPv4 Route Lookup in Ada

Given a destination IPv4 address, which interface should a router choose? This command-line project reads a routing table and a list of destinations, then writes the selected interface for each address. It uses **longest-prefix matching**, so a matching /24 route takes priority over a matching /16 route.

## Run the example

You’ll need GNAT (`gnatmake`) and a shell such as Bash or Zsh. Clone or download this repository, open a terminal in its root folder, and run the following.

```sh
cd "Network Project"
gnatmake routeur_simple.adb

cat > demo-routes.txt <<'EOF'
192.168.0.0 255.255.0.0 eth0
192.168.1.0 255.255.255.0 eth1
0.0.0.0 0.0.0.0 uplink
EOF

cat > demo-packets.txt <<'EOF'
192.168.1.15
192.168.2.50
203.0.113.9
EOF

./routeur_simple -t demo-routes.txt -q demo-packets.txt -r demo-results.txt
cat demo-results.txt
```

Each row in the routing table contains a network address, a subnet mask, and an interface. The `-t` flag selects the routing table, `-q` selects the destination list, and `-r` sets the output file.

### Expected output

```text
192.168.1.15 eth1
192.168.2.50 eth0
203.0.113.9 uplink
```

- `192.168.1.15` matches both local routes. The /24 prefix is more specific, so the router selects `eth1`.
- `192.168.2.50` matches the /16 route and goes to `eth0`.
- `203.0.113.9` falls back to the default /0 route and goes to `uplink`.

## Run the tests

From `Network Project`, build and run the address conversion and routing-table tests.

```sh
gnatmake test_adresses.adb && ./test_adresses
gnatmake test_table.adb && ./test_table
```

## Source files

- [`routeur_simple.adb`](Network%20Project/routeur_simple.adb) reads the routing table and destination list and writes the results.
- [`table.adb`](Network%20Project/table.adb) stores routes in a linked list and implements longest-prefix matching.
- [`adresses.adb`](Network%20Project/adresses.adb) converts IPv4 addresses between dotted-decimal text and their numeric representation.
