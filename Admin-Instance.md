# Admin Instance

Admin Instance functions and managers

## API managers

---

### Node Manager - (instance).nodes

#### List()

    Lists are present nodes

#### get(id)

    Returns found node by provided id, else returns null

- `id` - Node ID

#### create(params)

    Creates a node, then returns it

- `params`
  - `name` (String)
  - `description` (String) Nullable
  - `location_id` (Number)
  - `public` (Boolean) Nullable
  - `fqdn` (String)
  - `scheme` (`http` or `https`)
  - `behind_proxy`(Boolean) Nullable
  - `memory` (Number)
  - `memory_overallocate` (Number)
  - `disk` (Number)
  - `disk_overallocate` (Number)
  - `daemon_base` (String) Nullable
  - `daemon_listen` (Number)
  - `daemon_sftp` (Number)
  - `maintanance_mode` (Boolean) Nullable
  - `upload_size` (Number) Nullable

#### edit(id, params)

    Edits a node, then returns it

- `id` - Node ID
- `params`
  - `name` (String)
  - `description` (String) Nullable
  - `location_id` (Number)
  - `public` (Boolean) Nullable
  - `fqdn` (String)
  - `scheme` (`http` or `https`)
  - `behind_proxy`(Boolean) Nullable
  - `memory` (Number)
  - `memory_overallocate` (Number)
  - `disk` (Number)
  - `disk_overallocate` (Number)
  - `daemon_base` (String) Nullable
  - `daemon_listen` (Number)
  - `daemon_sftp` (Number)
  - `maintanance_mode` (Boolean) Nullable
  - `upload_size` (Number) Nullable

#### delete(id)

    Deletes a node

#### listAllocations(nodeId)

    Lists all allocations for a specific node

- `id` - Node ID


#### createAllocation(nodeId, params)

    Creates an allocation for a specific node

- `id` - Node ID
- `params`
  - `ip` (String)
  - `alias` (String) Nullable
  - `ports` (String Array)

#### deleteAllocation(nodeId, allocationId)

    Deletes an allocation from the node

- `nodeId` - Node ID
- `allocationId` - Allocation ID

### Location Manager - (instance).locations

#### list()

    Lists all present locations

#### get(id)

    Returns found location by provided id, else returns null

- `id` - Location ID

#### create(shortName, longName)

    Creates a location

- `shortName` (String)
- `longName` (String) - Will be automatically replaced with shortName if null

#### edit(id, shortName, longName)

    Edit the location by provided id

- `id` - Location ID
- `shortName` (String)
- `longName` (String) - Will be automatically replaced with shortName if null

#### delete(id)

    Deletes the location

## API functions

---

### call(endpoint, method, body)

    Internal function to call the API. Generally don't use it unless you know what you are doing

- `endpoint` - The endpoint of the api to call after `/application/`. Default: ' '
- `method` - The method to use on the request. Available methods:
  - `GET` (Default)
  - `POST`
  - `PATCH`
  - `PUT`
  - `DELETE`
- `body` - The request body. Default: `{}`