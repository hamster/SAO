# SAO Versions

[← Home](../README.md) · Previous: [← History](history.md) · Next: [The Connector →](connector.md)

> [!NOTE]
> **Who this is for:** anyone who needs to know which version a badge or add-on uses, and what's different between them.

## At a glance

**Table 1: SAO versions at a glance**

| Version   | Pins | Signals                          | Introduced | Status   |
| --------- | :--: | -------------------------------- | ---------- | -------- |
| v1        | 4    | VCC, GND, SDA, SCL               | *TODO*     | Legacy   |
| v1.69bis  | 6    | VCC, GND, SDA, SCL, GPIO1, GPIO2 | *TODO*     | Current  |

## v1 (original)

### Pinout

*TODO: pin table and diagram*

### Connector

*TODO*

### Notes

*TODO*

## v1.69bis (current)

### Pinout

<!-- This is the canonical v1.69bis pinout. The quick reference in the README mirrors it; update both together. -->

**Table 2: v1.69bis pinout**

| Pin | Signal | Notes                                  |
| :-: | ------ | -------------------------------------- |
|  1  | VCC    | 3.3 V supplied by the badge            |
|  2  | GND    | Ground                                 |
|  3  | SDA    | I²C data                               |
|  4  | SCL    | I²C clock                              |
|  5  | GPIO1  | General purpose, badge-defined         |
|  6  | GPIO2  | General purpose, badge-defined         |

*TODO: pinout diagram*

### Connector

*TODO*

### What changed from v1

*TODO*

### Notes

*TODO*

## Compatibility

*TODO: can a v1 SAO plug into a v1.69bis badge, and vice versa? What breaks, and what to watch for.*

## Non-standard and variant implementations

*TODO: badges or SAOs that deviate (different voltages, unkeyed headers, alternate orientations, "mini" SAOs, etc.)*

## Specification sources

*TODO: links to the published specs.*

---

[← Home](../README.md) · Previous: [← History](history.md) · Next: [The Connector →](connector.md)
