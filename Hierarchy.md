This is the current directory hierarchy of the Deep Harbor system

* `deepharbor` (Top-level directory)
  * `code` (All source code is below this directory)
    * `DHAdminPortal` - Administrative website
    * `DHDispatcher` - Listens for member changes and dispatches the change to downstream services (see `services` below)
    * `DHMemberPortal` - Website for new member signup and individual member maintenance
    * `DHService` - Web services for Deep Harbor. Uses oauth2 for access
    * `external` (services that interact with remote systems, e.g., Stripe, MailGun, etc.)
      * `DH2MG` - Deep Harbor to MailGun; sends emails to members
      * `ST2DH` - Stripe to Deep Harbor; listener for Stripe events (e.g., subscription created, etc.)
      * `WF2DH` - Waiver Forever to Deep Harbor; listener for signed waivers
    * `services` (Logic-based services for handling member changes)
      * `DHAccess` - Processes messages regarding RFID tags
      * `DHAuthorizations` - Invoked when a member's authorization status on a particular tool has changed
      * `DHIdentity` - Handles messages regarding member identification (e.g., name changes, initial setup, etc.)
      * `DHStatus` - Logic to handle what happens when membership status changes
    * `utilities` (generally non-interactive services that perform system-level functions)
      * [`RFID2DB`](wiki/RFID2DB) - Listens for access events from the RFID board and writes them to the database
    * `workers` (Components that perform specific tasks on individual external components like Active Directory)
      * `DH2AD` - Deep Harbor to Active Directory; provides services for interacting with Active Directory for member data
      * `DH2RFID` - Deep Harbor to RFID; provides services for registering and enabling member fobs for door access
      * `DHADController` - Contains all the code to interact with Active Directory and B2C (Azure-based SSO system)
      * `DHRFIDReader` - Contains all code to send and receive messages from the RFID controller board
  * `pg` (All Postgresql-specific files)
    * `db-init` - Invoked by Docker Compose for setting up the database container
    * `sql` - Contains the schema definition file. All DDL is located here    
  * `tools` (scripts to back up the database, generate oauth2-compatible secrets, etc.)
  