Below are notes from the two-year OTP development workshop held in Portland in July 2011. See [agenda](https://github.com/openplans/OpenTripPlanner/wiki/2011-OTP-Workshop) for full schedule.

## Wednesday, July 13

### Technical Overview

 * Hosting models are important for agencies of all sizes, esp. for early stage test/development.
 * Data management, particularly important for regional transit systems
 * OTP replacement at TriMet
    * How to transition from ATIS?
    * How does TriMet's migration process differ from transitions at other agencies?
    * How will customer service interfaces be handled post-ATIS?
 * OTP Service Discovery -- How to share OTP service availability with client/apps that need this data?
 * OSM -- RoadMatcher conflation software


### GTFS Data Management Tools


 * GTFS data exchange: lists and archives data feeds 

 * Can we build comparison tools that allow inter-agency coordination for stop/schedule changes?

 * Role for FTA coordination/aggregation?

 * Specific agency experiences

    * Toronto: encourage operators to export gtfs, challenges stitching data together from separate feeds

    * Humboldt County: multi-agency feed created via Trillium software. Agencies can see but not modify other agency's stops

    * NYC --regional data standard database.

    * Seattle area: Sound Transit, King Co. Metro, etc.
        * ST service operated by KCM and vice versa
        * How to aggregate service that is expressed in different formats?
        * Is there QC on how feeds from different providers integrate?

 * User feedback -- how to route to the right person with the agency (customer rep might not be the right person)

 * GTFS data cleaning/validation
    * What about "valid" data that's wrong (e.g. taking a train from the stoarage yard)?
    * Can we build tools that help solve issues at a conceptual level?


## Thursday, July 14

### Planning for year ahead and OTP feature roadmap.

#### Anyaltical Applications for OTP

 * Shortest path tree: generate a path from one point to everywhere
 * Isochrone maps – shortest path from all points to all points (e.g. walkscore, transit score) – indicates a place's general levels of accessibility.
 * Time geography maps, space-time prism - demarcates the spatial extent of places that can be accessed within a given time-frame 
 * Agency data -- how to leverage for analysis?
    * Ridership, e.g. TriMet has boardings/exits at every stop
    * Onboard rider surveys
 * Volpe center is interested in mega-regions for planning, particularly in intercity services.
 * Cost reduction/optimization: reducing/changing stops to improve timing.
 * Help communicate to public consequences / impacts of changes to network (e.g. service reductions / additions)
 * Use Census, address point data to analyze population distributions
 
 * Consider trip planner query data as an expression of demand; validate against automatic passenger counters or other existing data sources
 * Utah bubble maps developed using fare collection, APC: possible to combine with query/trip planner sources?
 * Privacy issues: search logging /how to ensure anonymity? 

#### Other Feature Possibilities:
 
 * Multi-destination routing
 * Missed buses or fragility of service, mapping where service might not function too well
 * Real-time service visibility (active/historical information), similar to flight tracking services (e.g. Flight Aware)
 * Measure carbon footprint (metro - links survey of current implementation practices) 
 * parking information (its smart parking information, particularly relevant to park and ride users). problems of encouraging people to park in inappropriate areas
 * Integration of van-pool, ride-share into trip-planner
 * Long-term: integrated trip planner allow intra-regional planning
    * Service discovery to expose data for multi-jurisdiction planning
    * SFMTA is an example, but many metro regions don't have 
    * Federated search: bounding box, multi-jurisdiction
    * Gap analysis for multi-provider trips
    * National-level: who maintains service discovery meta-data, 
 * How does system map fit into OTP interface?
 * Automated demos for agencies / "out of the box" experience
    * Some agencies can't set up on own
    * Quick five-day? demo that consumes existing GTFS
    * Potential for multi-agency data loading
 * Call center / CRM integration issues
    * Paratransit / demand response
    * Fixed service: info about the customer, call routing, information about service provided, performance reporting
    * IVR provides service info for scheduled and real-time 
    * Customer complaints
    * Determination of driver responsibilities
 * Provide success stories for different agency sizes
 * System health communication (e.g., poor service today on ___)
 * Handle group / field trips requiring reservations
 * Incorporate private shuttles into trip planners (e.g. Msft) 
 * Capacity-based real-time information to inform trip planning -- e.g. bike rack, wheelchair space availability
 * Real-time rerouting
    * Adverse weather / emergency re-route path, preemptive communication of alt-routes
    * How to communicate re-route information as service changes are madw?
    * Improvisation on re-routes
    * Use SIRI/real-time inference on re-routes
    * Use inference algorithm to help manage re-route analysis
  * Allow 311 service requests for transit infrastructure

#### Must haves for Portland beta:
  * More detailed information available to customer service mode
  * Preferred transfers editor (currently provided by ATIS but data can't be pulled from HASTUS)
  * Data workflow for changes (permissions for editing, visibility and propagation)
  * Bike preferences triangle
  * Real-time alerts - GRTFS integration
  * Ability to print route maps
  * Email, social media sharing
  * Fare calculations
  * API stability/versioning
  * (x,y), top-left bounding box
  * HTML 5 mobile interface
  * Text-based, text messaging interface. 
      * how to manage geo-coding?
  * Map-based feedback form in trip planner
      * Building a ui/admin around feedback?


### Community Participation

 * University engagement, mind-share with younger developers that might be help move platforms forward
 * Better support for internationalization efforts
 * Give people credit / make sure community is reflected in the site
 * Streamlined web presence -- Merging existing .com/.org sites 
 * How to message procurement opportunities? -- Moodle as an example
 * Clarify differences between capital purchase and operational costs / services
    * Can qualify as capital expenditure because the software has a physical deliverable
    * Capitalize initial procurement, software development, & data collection; operating / services for future support


  
## Friday, July 15

### Development planning

 * Focus on getting new folks up and running
 * Continue effort for quick responses (< 24 hrs) on lists  
 * Move internal discussions away from personal email to the mailing lists / wiki
 * Ticketing system, mailing list and IRC -- need for better integration / cross-visibility
 * Road mapping -- how to summarize?
 * Clarify use of branches  
 * Ticketing system -- review status of tickets, clean-up outdated ones
 * Used wiki to document explorations, works in progress  
 * RSS feed for website tools (could we provide rss feeds for particular wiki pages?)
 * Crediting contributors  (svn status, looking at commit logs, etc.)
 * Stakeholder communication: prioritization, advocacy, etc.
 * Developer sync-up
    * How to get everyone who cares together at the same time to make that a real conversation
    * IRC vs phone: alternate week to week? Email poll about venue and times?
 * Better communication about internationalization opportunities
 * Clarify coding standards / stylistic considerations
 * Better articulation of point release process
 * QA - think about process / staffing / time requirements
 * Pre-release testing -- make better use of data from agencies and agency expertise
 * Collaborative test development (agency test harnesses can be shared with the entire community)

### Immediate Tasks: 

 * Website redesign / merge .org & .com (David E)
 * Git migration (David T)
 * Resume weekly developer sync-up (David E)


### OTP Suggestions from the TriMet team:

 * See summary spreadshhet
