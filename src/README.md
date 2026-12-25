# Firmware source

Initial diagnostic only. Initializes the SX1276 in FSK mode at 868.95 MHz without enabling packet reception or transmission. This is not a working wM-Bus decoder.

Next: validate exact PHY settings and frame format from APT-WMBUS-NA-1 documentation/captures, then implement an interrupt-driven receive buffer and raw hexadecimal logging.
