# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).


## [unreleased]

### Added
### Changed
- SIT pins: tig 0.18.0a4, forge 0.16.0-alpha.6, forge-py 0.11.0a1, hitide-backfill-lambdas 0.8.0a1, postworkflow-normalizer 0.9.0a1
### Deprecated
### Removed
### Fixed


## [0.15.2]

### Added
### Changed
- Update forge 0.15.1
- Update forge to 0.15.2
- Update tig to 0.17.1
- Update forge-py to 0.10.0
- Update CMA layer to 2.0.6
- Update poetry.lock dependencies
### Deprecated
### Removed
- Removed unused `metadata_aggregator_version` terraform variable
### Fixed


## [0.15.1]

### Added
- `find-swot-global-bounds` accepts `-sd/--start-date` and `-ed/--end-date` (or `start_date`/`end_date` in the backfill config) to limit the CMR search range; the monthly chunks are trimmed to that range
### Changed
### Deprecated
### Removed
### Fixed


## [0.15.0]

### Added
- [issue/79] (https://github.com/podaac/tva-meta/issues/79): Added `find-swot-global-bounds` CLI and `find_problematic_geometries.py` script to identify SWOT granules with global bounding boxes and no g-polygons (see FIND_SWOT_GLOBAL_BOUNDS.md)
### Changed
- Updated cumulus to v22.4.3
- Updated metadata aggregator to 8.12.0
- Updated forge/tig/dmrpp workflow for 409 conflicts
- Update forge 0.15.0
- Update forge-py 0.9.0
- Update tig 0.17.0
### Deprecated
### Removed
### Fixed


## [0.14.0]

### Added
### Changed
- Updated forge-py to 0.8.0
- Updated tig to 0.16.0
- Update forge to 0.8.0
- Updated cumulus-postworkflow-normalizer 0.7.0
- Update dmrpp version to 6.2.5
- Update to use terraform 1.12.2
- Update github actoins cumulus build to just download zip file
- Update cumulus metadata aggergator 8.11.0
- Update hitide-backfill-lambdas to 0.6.0
### Deprecated
### Removed
### Fixed


## [0.13.0]

### Added
### Changed
- Updated forge-py to 0.7.0
- Updated tig to 0.15.0
- Updated Python to 3.12
- Updated mysql to 8.4
- Updated cumulus-postworkflow-normalizer 0.6.0
- Updated hitide-backfill-lambdas to 0.5.0
- Updated poetry to 2.3.2
### Deprecated
### Removed
### Fixed


## [0.12.1]

### Added
### Changed
- [issue-71] (https://github.com/podaac/hitide-backfill-tool/issues/71): Update database mysql 5.7 to mysql 8.0
### Deprecated
### Removed
### Fixed


## [0.12.0]

### Added
- [issue/73] (https://github.com/podaac/hitide-backfill-tool/issues/73): Setup requester pay for forge, tig, forge-py, dmrpp
- [issue/72] (https://github.com/podaac/hitide-backfill-tool/issues/72): Setup HiTIDE Tools as a Carpathia tool for running in the cloud
### Deprecated
### Removed
### Fixed


## [0.11.0]

### Added
- Added test to test env module urls
- Updated poetry version to 2.1.3
- Updated cumulus-metadata_aggregator to release 8.10.0
- **PODAAC-6829**
  - Updated dmrpp to version 6.1.1
  - Updated cumulus to 20.1.2
  - Updated sns topic permission to allow cross publish from cumulus env
- [issue/59] (https://github.com/podaac/hitide-backfill-tool/issues/59): Update dmrpp-generator to 6.1.1
- [issue/62] (https://github.com/podaac/hitide-backfill-tool/issues/62): Rotate backfill-tool EC2 images
- [issue/63] (https://github.com/podaac/hitide-backfill-tool/issues/63): Update tig release to 0.13.3 and forge-py release to 0.5.0
### Deprecated
### Removed
### Fixed


## [0.10.2]

### Added
- Updated releasing to pypi.org and test.pypi.org using trusted publishing
### Deprecated
### Removed
### Fixed


## [0.10.0]

### Added
- Updated to require --image, --footprint, and --dmrpp to be explicitly defined in args or input config
- Added a new input argument *granule-list-file* to input a specific list of granules to process,
  and ignore start-date, end-date, cycles, etc
  - List can be a list of GranuleURs or granule concept-IDs
- Update db size from t2.micro to t3.micro
- Made arguments *--cumulus-configurations* and *--default-message-config* optional in preview mode
- Added check before backfilling images to verify if image generation is enabled in forge-tig configuration
- Updated cumulus-postworkflow-normalizer to 0.4.1
- Updated hitide-backfill-lambdas to 0.4.1
- Update metadata aggregator to cumulus-metadata-aggregator-8.10.0-alpha.2-SNAPSHOT
- Update forge-py memory to 2048
- Added in forge-py fargate
- Updated forge and tig workflow to fork based on granule size when determine lambda or fargate
- Updated github actions workflow and versioning
- Update regression script to test specific forge forge-py tig collections
- Updated forge-py to 0.4.0
- Update forge to 0.12.1
- Update tig to 0.13.1
### Deprecated
### Removed
### Fixed
- Fixed bug that prevented updating cmr opendap url when dmrpp file already exists
- Fixed bug with footprints less than 3 points (Ring has fewer than 3 points, so orientation cannot be determined)


## [0.9.0]

### Added
- Updated regression and memory profiling scripts
- Updated CLI preview message to note that messages sent count might not be same as actual execution
- Moved repo to Github.com [hitide-backfill-tool](https://github.com/podaac/hitide-backfill-tool)
  - Updated cumulus cluster template
  - Made default_message_config.json an argument file
  - Implemented Github Actions to Build and Deploy to AWS
### Deprecated
### Removed
### Fixed


## [0.8.1]

### Added
- Updated to use Github.com [hitide-backfill-lambdas](https://github.com/podaac/hitide-backfill-lambdas) repo
- Updated cluster settings
### Deprecated
### Removed
- Removed using hitide-backfill-post-step and hitide-backfill-sqs-to-step
### Fixed


## [0.8.0]

### Added
- Updated to terraform 1.5.3
- Added Dmrpp Lambda and update to 5.0.1
- Updated tig to 0.12.0 to allow terraform 1.5.3 update
- Updated forge to 0.11.0 to allow terraform 1.5.3 update
- Updated post to cmr and hyrax metadata updates lambda modules from cumulus 18.2.0
- Updated postworkflow normalizer now it computes a workflow flag for ecs_lambda to help determine to use lambda or ecs based on a granule size.
- Updated to use Github.com [cumulus-postworkflow-normalizer](https://github.com/podaac/cumulus-postworkflow-normalizer) repo
### Deprecated
### Removed
### Fixed


## [0.7.0]

### Added
- Added forge-py to generate footprints for specific collections 
- Update to deploy
### Deprecated
### Removed
### Fixed


## [0.6.0]

### Added
- Updated tig to 0.11.0
- Updated to have a regression test to call backfilling on all forge/tig collections
- Added a sort order for cmr based on date
- Changed tig memory to 3.5 gb
- Added in a memory profiler for lambda functions maily for tig
- updated message_visibility_timeout to 18000
### Deprecated
### Removed
### Fixed


## [0.5.1]

### Added
- Updated tig to 0.10.0
### Deprecated
### Removed
### Fixed


## [0.5.0]

### Added
- Updated tig to 0.9.0 
- Updated forge 0.10.0
- Updated backfill-post to 0.3.0
- Updated backfill-sqs-to-step to 0.3.0
- Updated how tig, forge, backfill_post_step, and backfill_sqs_to_step is deployed to each environment with override variables
- Added output granule count with both footprint and bbox
- Renamed monthly_counts to monthly_results.  Now return full granule object instead of just the count
- Updated python dependency libraries
### Deprecated
### Removed
### Fixed


## [0.4.1]

### Added
- Updated service uat disk space to from 100 GB to 600 GB
- Updated number of ec2 to 2 for dmrpp
- Added a replay script to move messages from dead letter queue to regular queue
- Updated number of ec2 servers to t3.micro and 50 with 50 gb each
- Updated python libraries
- Updated tig fargate memory to 16 gb
- Updated to cumulus 16.1.2
- Updated CMA layer to 2.0.3
- Updated forge 0.9.0 and tig 0.8.0
- Updated library versions to latest to fix security issues
- Added cumulus normalizer to filter out unecessary data for forge tig dmrpp workflows
### Deprecated
### Removed
### Fixed

## [0.4.0]

### Added
- Updated the cmr request to retry on failures
- Updated Jenkins docker image to a snyk base image
- Added output granule concept IDs for missing images, footprints, and dmrpps
- Updated forge 0.8.0 and tig 0.7.0
- Updated library versions to latest to fix security issues
### Deprecated
### Removed
### Fixed

## [0.3.4]

### Added
- Fix dmrpp workflow to keep revision id 
- Add cycle parameter to cli
- Update Updated dmrpp-generator v4.0.9
- Update tig to public 0.6.2
- Update forge to public 0.7.5
- Add a monthly count totals table output by Year-Month
### Deprecated
### Removed
### Fixed


## [0.3.3]

### Added
- **PODAAC-5418**
  - Add ability to backfil swot collections
- **PODAAC-5320**
  - Add timeout to forge and tig fargate steps
- **PODAAC-5321**
  - Allow tig and forge fargate to scale to 100
- **PODAAC-5280**
  - Check forge/tig configuration before backfilling collection to make sure we can for footprints
- **update aggregator**
  - Updated cumulus-metadata-aggregator v8.4.0
- **PODAAC-5274**
  - update post step lambda to make raw sql query count
- **update_ebs**
  - turn on docker debug mode
  - update ops ebs to 600 gb
  - change ops running container to 50
  - update jenkins to deploy to ops on changelog
- **update dmrpp-generator**
  - Updated dmrpp-generator v4.0.7
- **update tig and forge**
  - Updated tig v0.5.0
  - Updated forge v0.7.0
### Deprecated
### Removed
### Fixed
### Security


## [0.3.2]

### Added
- **update_ebs
  - update ebs volume type to gp3 and ops size to 400gb
### Deprecated
### Removed
### Fixed
### Security


## [0.3.1]

### Added
- **PODAAC-5126**
  - Added DMRPP file generation and CMR OpenDAP URL update capability
- **Fargate Changes**
  - Added fargate terraform resources, added in forge and tig fargate
- **PODAAC-5128**
  - Add DMRPP workflow.
- **PODAAC-5143**
  - added ECS facility for docker image to run upon
- **PODAAC-5229**
  - update post lambda to process dmrpp workflows
### Deprecated
### Removed
### Fixed
### Security


## [0.2.0]

### Added
- **PODAAC-4881**
  - Add script failed_workflow.py to find unique errors in step function workflows
- **Update jenkins**
  - Update jenkins branch to have deploy sit and uat triggers
  - Now using tig v0.4.0, forge v0.5.1, and cumulus-metadata-aggregator v8.1.0
### Deprecated
### Removed
### Fixed
### Security


## [0.1.0]

### Added
- **PODAAC-4425**
  - Initial development of cli tool
  - Includes backfill and create-backfill-config scripts
- **PODAAC-4424**
  - Implementation of hitide backfill terraform infrastructure.
### Deprecated
### Removed
### Fixed
- **PODAAC-4771**
  - Properly parses s3 bucket information from s3 urls that
    contain multiple directories in the path.
### Security
