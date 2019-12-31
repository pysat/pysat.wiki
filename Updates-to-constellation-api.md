**Problem:**  `_constellation.add` calls `ssnl`, which is deprecated as of pysat 3.0.0. (see issue #303).

The `add` and `difference` methods can be combined to minimize code, but this requires a change in api.

Current API (2.1.0)
-------------------

add(self, bounds1, label1, bounds2, label2, bin3, label3, data_label)

difference(self, instrument_a, instrument_b, bounds, data_labels, cost_function)

where        bounds = [(label1a, label1b, bins1),
                  (label2a, label2b, bins2),
                  (label3a, label3b, bins3)]