## Node Control

Node Noodle contains the facility to stop and start the Node when an Alert level is triggered.   This has some caveats, and must be carefully understood to avoid issues and corruption.

The most basic usage would be:

./noodle -t "./zcoin-cli stop" -s "./zcoind"

Node Noodle will send a stop command when there are 5 consecutive failures that are 3x behind the current block time.

Node Noodle will then wait for 5 minutes before issuing the start command.  If the Node does not catch up enough by the time of the next alert, then another restart will happen.   This could result in many restarts, although there would be enough time between them for the Node to catch up if everything was working normally.

This option is best used with -a so alerts would be emailed.