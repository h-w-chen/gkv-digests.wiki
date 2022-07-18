# KPI Test Plan, 730 milestone

## Purpose of 730 test plan
* collect some KPI data of regioneless kv-store golang impl;
* to help to evaluate system overall design trends;

## Capacity target
| category | target value | note |
| ---  | ---  | --- |
| #key | 1000 | |
| #rev | 1000 | total rev |

## Scenario target
#### CD ops
| op | target value | note |
| ---  | ---  | --- |
| %write | 50% | 1-5 keys per op |
| %delete | 50% | |

#### RO ops
| op | target value | note |
| ---  | ---  | --- |
| %read | 100% | w/ preparation of data |

#### Range ops
| op | target value | note |
| ---  | ---  | --- |
| %range query | 100% | w/ preparation of data |

#### Update ops
| op | target value | note |
| ---  | ---  | --- |
| %write | 100% | w/ preparation of data |

#### Balanced ops
| op | target value | note |
| ---  | ---  | --- |
| %write | 33% | 1-5 keys per op |
| %read | 33% | single key read |
| %query | 33% | multi keys range query |


## Configuration target
plan to run tests at AWS
* 1 rkv service
* 2 backend redis servers
  * in local region
  * in 2 remote regions

## Testing tools and facilities
* go-ycsb w/ rkv driver
* jaeger