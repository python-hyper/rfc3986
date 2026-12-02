2.x.y - 202z-aa-bb
------------------

- Fix bug where an IPv6 host literal containing an embedded IPv4 address
  with an out-of-range octet (e.g. ``[::256.1.1.1]``) was incorrectly
  reported as a valid host. The dec-octets of the embedded IPv4 address
  are now range-checked, as is already done for a bare IPv4 host.

.. links below here
