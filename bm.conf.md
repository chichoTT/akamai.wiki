#! /bin/bash
#
# For information about the configuration options use:
# ./checker.sh -m 
#
# Format example:
# bms p GET https://www.akamai.com / krs-cmd
bms s GET http://$NAME.akamai-lab.com / aka-arb
bms s GET http://$NAME.akamai-lab.com / tra-ikb
bms s GET http://$NAME.akamai-lab.com / tra-dvf
bms s GET http://$NAME.akamai-lab.com / tra-req
bms s GET http://$NAME.akamai-lab.com / act-cok