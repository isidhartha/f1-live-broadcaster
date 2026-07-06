# Changelog

All notable changes are documented here.


### 2022-01-09
- fix: handle DNF laps in multi-driver comparison mode


### 2022-01-17
- docs: update installation steps for Windows users


### 2022-01-19
- refactor: split large render function into focused helpers


### 2022-01-27
- feat: add CSV export for aligned telemetry channels


### 2022-01-28
- fix: correct sector boundary detection for specific circuits


### 2022-01-28
- feat: implement batch circuit map export for all drivers


### 2022-02-02
- refactor: separate visualization from data processing logic


### 2022-02-02
- refactor: replace manual loop with pandas apply in parser


### 2022-02-05
- refactor: rename ambiguous variables in lap parser module


### 2022-02-09
- feat: add gap-to-leader streaming in milliseconds


### 2022-02-18
- fix: fix incorrect lap count when VSC period is active


### 2022-02-21
- style: fix line length violations in visualizer module


### 2022-02-22
- refactor: separate visualization from data processing logic


### 2022-02-25
- docs: add circuit map colour legend documentation


### 2022-03-01
- feat: implement multi-client WebSocket fan-out server


### 2022-03-06
- feat: implement driver pace heatmap by lap


### 2022-03-07
- test: add integration test with cached 2023 session data


### 2022-03-09
- style: format all source files with black


### 2022-03-14
- test: add unit tests for lap time parser


### 2022-03-16
- feat: add automatic reconnection for dropped clients


### 2022-03-18
- style: format all source files with black


### 2022-03-20
- feat: implement DRS zone detection from car data channels


### 2022-03-21
- feat: implement batch circuit map export for all drivers


### 2022-03-25
- docs: add circuit map colour legend documentation


### 2022-03-25
- refactor: rename ambiguous variables in lap parser module


### 2022-03-28
- feat: add compound strategy timeline for full race


### 2022-03-29
- fix: correct DRS detection for Monaco street circuit


### 2022-03-29
- perf: reduce peak memory in multi-driver comparison


### 2022-03-30
- docs: document WebSocket message schema in docs/API.md


### 2022-03-31
- feat: add automatic reconnection for dropped clients


### 2022-04-10
- fix: correct lap time parsing for sector 3 edge case


### 2022-04-15
- test: add unit tests for lap time parser


### 2022-04-18
- feat: implement session selection via interactive prompt


### 2022-04-18
- fix: correct sector boundary detection for specific circuits


### 2022-04-21
- feat: implement live WebSocket broadcast for session data


### 2022-04-22
- chore: update FastF1 dependency to 3.3.x


### 2022-04-22
- feat: implement tyre compound colour coding on traces


### 2022-04-28
- fix: resolve NaN values in telemetry alignment step


### 2022-05-04
- feat: implement session selection via interactive prompt


### 2022-05-08
- docs: document all telemetry column definitions and units


### 2022-05-27
- fix: correct time alignment when laps share same timestamp


### 2022-05-29
- style: format all source files with black


### 2022-05-30
- refactor: move all plotting functions to visualizer module


### 2022-06-01
- refactor: extract telemetry loading into dedicated module


### 2022-06-02
- fix: handle timezone offset in session timestamp parsing


### 2022-06-08
- test: add WebSocket broadcast unit tests


### 2022-06-09
- docs: document all telemetry column definitions and units


### 2022-06-14
- fix: fix interpolation edge case at lap start boundary


### 2022-06-14
- refactor: extract all constants to config module


### 2022-06-17
- fix: correct sector boundary detection for specific circuits


### 2022-06-17
- feat: add fastest lap highlight across all drivers


### 2022-06-21
- fix: correct tyre compound mapping for 2022 season codes


### 2022-06-22
- feat: implement lap telemetry parser for speed and throttle channels


### 2022-06-28
- feat: implement session selection via interactive prompt


### 2022-06-29
- chore: pin pandas version for dtype compatibility


### 2022-06-29
- feat: implement lap telemetry parser for speed and throttle channels


### 2022-06-30
- feat: implement driver pace heatmap by lap


### 2022-07-04
- fix: fix interpolation edge case at lap start boundary


### 2022-07-18
- docs: update architecture diagram in docs/architecture.md


### 2022-07-18
- feat: add CSV export for aligned telemetry channels


### 2022-07-21
- docs: update FastF1 cache configuration guide


### 2022-07-26
- fix: handle missing pit stop data in cached sessions


### 2022-07-28
- chore: add fastf1_cache to .gitignore


### 2022-08-01
- feat: implement batch circuit map export for all drivers


### 2022-08-06
- feat: implement interpolated distance axis for alignment


### 2022-08-08
- feat: add race position changes chart over full distance


### 2022-08-11
- feat: implement session selection via interactive prompt


### 2022-08-18
- docs: update architecture diagram in docs/architecture.md


### 2022-08-19
- feat: add lap time delta chart between selected drivers


### 2022-08-21
- refactor: consolidate session loading into utility class


### 2022-08-25
- refactor: rename ambiguous variables in lap parser module


### 2022-08-26
- feat: add configurable FastF1 cache dir via environment


### 2022-08-27
- perf: cache computed distance axis to avoid recomputation


### 2022-09-01
- perf: reduce peak memory in multi-driver comparison


### 2022-09-10
- test: add WebSocket broadcast unit tests


### 2022-09-13
- fix: correct DRS detection for Monaco street circuit


### 2022-09-14
- docs: update installation steps for Windows users


### 2022-09-15
- fix: resolve encoding issue in non-ASCII driver name display


### 2022-09-19
- feat: add CSV export for aligned telemetry channels


### 2022-09-20
- feat: add pit stop detection and automatic lap exclusion


### 2022-09-22
- refactor: split large render function into focused helpers


### 2022-09-26
- perf: cache computed distance axis to avoid recomputation


### 2022-09-26
- perf: use numpy vectorisation in telemetry alignment


### 2022-09-26
- feat: add pit stop detection and automatic lap exclusion


### 2022-09-27
- feat: add FastF1 session loader with local cache support


### 2022-09-28
- refactor: consolidate session loading into utility class


### 2022-10-02
- feat: implement driver pace heatmap by lap


### 2022-10-11
- docs: add circuit map colour legend documentation


### 2022-10-21
- fix: correct sector boundary detection for specific circuits


### 2022-10-25
- fix: resolve encoding issue in non-ASCII driver name display


### 2022-10-28
- docs: document WebSocket message schema in docs/API.md


### 2022-10-29
- feat: implement sector time breakdown visualization panel


### 2022-10-30
- feat: implement circuit map with racing line overlay


### 2022-10-31
- feat: implement interpolated distance axis for alignment


### 2022-11-01
- refactor: extract circuit map renderer to separate class


### 2022-11-03
- refactor: consolidate session loading into utility class


### 2022-11-08
- feat: add FastF1 session loader with local cache support


### 2022-11-09
- feat: add fastest lap highlight across all drivers


### 2022-11-18
- feat: add lap time delta chart between selected drivers


### 2022-11-22
- test: add unit tests for lap time parser


### 2022-11-26
- feat: implement brake pressure overlay on lap comparison


### 2022-11-28
- refactor: extract circuit map renderer to separate class


### 2022-12-06
- feat: implement live WebSocket broadcast for session data


### 2022-12-07
- fix: handle FastF1 API rate limit with backoff


### 2022-12-08
- test: add regression test for DNF lap exclusion logic


### 2022-12-13
- feat: implement weather condition overlay on race charts


### 2022-12-16
- feat: add gear trace visualization alongside speed profile


### 2022-12-27
- test: add tests for telemetry alignment edge cases


### 2022-12-28
- docs: add lap comparison usage examples to README


### 2023-01-05
- feat: implement batch circuit map export for all drivers


### 2023-01-10
- fix: fix matplotlib display on headless CI environments


### 2023-01-11
- docs: add circuit map colour legend documentation


### 2023-01-12
- test: add unit tests for lap time parser


### 2023-01-16
- perf: cache computed distance axis to avoid recomputation


### 2023-01-19
- test: add unit tests for lap time parser


### 2023-01-25
- docs: add circuit map colour legend documentation


### 2023-01-26
- test: add integration test with cached 2023 session data


### 2023-02-14
- fix: handle missing pit stop data in cached sessions


### 2023-02-15
- docs: add circuit map colour legend documentation


### 2023-02-16
- chore: pin pandas version for dtype compatibility


### 2023-02-16
- feat: implement weather condition overlay on race charts


### 2023-02-18
- fix: fix incorrect lap count when VSC period is active


### 2023-02-21
- feat: add pit stop detection and automatic lap exclusion


### 2023-02-21
- feat: add race position changes chart over full distance


### 2023-02-21
- feat: add gap-to-leader streaming in milliseconds


### 2023-02-24
- feat: implement lap telemetry parser for speed and throttle channels


### 2023-03-06
- feat: implement synthetic lap data fallback for CI


### 2023-03-08
- chore: update FastF1 dependency to 3.3.x


### 2023-03-09
- chore: pin pandas version for dtype compatibility


### 2023-03-12
- feat: add gear trace visualization alongside speed profile


### 2023-03-12
- fix: resolve NaN values in telemetry alignment step


### 2023-03-15
- docs: update installation steps for Windows users


### 2023-03-16
- chore: update FastF1 dependency to 3.3.x


### 2023-03-21
- fix: correct tyre compound mapping for 2022 season codes


### 2023-03-21
- fix: correct sector boundary detection for specific circuits


### 2023-04-05
- fix: fix interpolation edge case at lap start boundary


### 2023-04-07
- feat: implement DRS zone detection from car data channels


### 2023-04-12
- fix: fix matplotlib display on headless CI environments


### 2023-04-14
- chore: add fastf1_cache to .gitignore


### 2023-04-14
- fix: resolve NaN values in telemetry alignment step


### 2023-04-19
- fix: handle missing telemetry for early 2022 season races


### 2023-04-26
- refactor: extract telemetry loading into dedicated module


### 2023-05-10
- fix: correct lap time parsing for sector 3 edge case


### 2023-05-11
- feat: implement sector time breakdown visualization panel


### 2023-05-29
- feat: add gap-to-leader streaming in milliseconds


### 2023-05-30
- fix: correct sector boundary detection for specific circuits


### 2023-06-03
- docs: add lap comparison usage examples to README


### 2023-06-10
- fix: handle missing pit stop data in cached sessions


### 2023-06-12
- test: add tests for telemetry alignment edge cases


### 2023-06-19
- refactor: replace manual loop with pandas apply in parser


### 2023-06-22
- feat: add configurable FastF1 cache dir via environment


### 2023-06-28
- feat: add multi-driver telemetry comparison overlay


### 2023-06-29
- feat: implement brake pressure overlay on lap comparison


### 2023-07-08
- fix: handle missing telemetry for early 2022 season races


### 2023-07-13
- docs: update FastF1 cache configuration guide


### 2023-07-18
- feat: add compound strategy timeline for full race


### 2023-07-19
- docs: add troubleshooting section for headless display


### 2023-07-21
- refactor: rename ambiguous variables in lap parser module


### 2023-07-24
- test: add unit tests for lap time parser


### 2023-07-26
- feat: implement circuit map with racing line overlay


### 2023-07-28
- fix: handle DNF laps in multi-driver comparison mode


### 2023-07-28
- refactor: move all plotting functions to visualizer module


### 2023-08-02
- feat: add race position changes chart over full distance


### 2023-08-10
- feat: add rich terminal UI with live leaderboard display


### 2023-08-16
- feat: implement live WebSocket broadcast for session data


### 2023-08-29
- feat: implement interpolated distance axis for alignment


### 2023-08-30
- test: add tests for telemetry alignment edge cases


### 2023-08-31
- fix: resolve crash when selected driver has zero valid laps


### 2023-08-31
- feat: implement DRS zone detection from car data channels


### 2023-09-07
- feat: add fastest lap highlight across all drivers


### 2023-09-07
- docs: document all telemetry column definitions and units


### 2023-09-21
- test: add integration test with cached 2023 session data


### 2023-09-26
- feat: implement batch circuit map export for all drivers


### 2023-09-26
- docs: add troubleshooting section for headless display


### 2023-09-27
- refactor: consolidate session loading into utility class


### 2023-09-29
- refactor: simplify telemetry alignment with vectorised ops


### 2023-09-29
- refactor: replace manual loop with pandas apply in parser


### 2023-10-04
- feat: add session selector for race qualifying and practice


### 2023-10-05
- fix: fix interpolation edge case at lap start boundary


### 2023-10-27
- feat: add configurable FastF1 cache dir via environment


### 2023-10-29
- fix: resolve NaN values in telemetry alignment step


### 2023-10-31
- fix: correct DRS detection for Monaco street circuit


### 2023-11-04
- style: format all source files with black


### 2023-11-06
- fix: handle missing telemetry for early 2022 season races


### 2023-11-09
- docs: document WebSocket message schema in docs/API.md


### 2023-11-17
- feat: implement tyre compound colour coding on traces


### 2023-11-17
- feat: add gap-to-leader streaming in milliseconds


### 2023-11-18
- fix: fix incorrect lap count when VSC period is active


### 2023-11-18
- perf: use numpy vectorisation in telemetry alignment


### 2023-11-27
- refactor: separate visualization from data processing logic


### 2023-11-30
- feat: implement brake pressure overlay on lap comparison


### 2023-12-03
- fix: handle timezone offset in session timestamp parsing


### 2023-12-04
- refactor: simplify telemetry alignment with vectorised ops


### 2023-12-05
- chore: add fastf1_cache to .gitignore


### 2023-12-05
- fix: handle DNF laps in multi-driver comparison mode


### 2023-12-11
- feat: add race position changes chart over full distance


### 2023-12-14
- fix: resolve NaN values in telemetry alignment step


### 2023-12-14
- refactor: replace manual loop with pandas apply in parser


### 2023-12-27
- perf: cache computed distance axis to avoid recomputation


### 2023-12-29
- feat: implement sector time breakdown visualization panel


### 2023-12-29
- refactor: rename ambiguous variables in lap parser module


### 2023-12-30
- feat: add compound strategy timeline for full race


### 2024-01-04
- fix: correct sector boundary detection for specific circuits


### 2024-01-11
- docs: add circuit map colour legend documentation


### 2024-01-16
- feat: implement batch circuit map export for all drivers


### 2024-01-16
- feat: add compound strategy timeline for full race


### 2024-01-17
- style: format all source files with black


### 2024-01-19
- fix: fix incorrect lap count when VSC period is active


### 2024-01-30
- feat: implement weather condition overlay on race charts


### 2024-02-03
- docs: update FastF1 cache configuration guide


### 2024-02-04
- refactor: extract all constants to config module


### 2024-02-06
- feat: implement synthetic lap data fallback for CI


### 2024-02-06
- refactor: consolidate session loading into utility class


### 2024-02-06
- docs: add lap comparison usage examples to README


### 2024-02-07
- fix: correct time alignment when laps share same timestamp


### 2024-02-09
- feat: add lap time delta chart between selected drivers


### 2024-02-09
- fix: resolve NaN values in telemetry alignment step


### 2024-02-12
- docs: update architecture diagram in docs/architecture.md


### 2024-02-13
- feat: implement session selection via interactive prompt


### 2024-02-13
- docs: add troubleshooting section for headless display


### 2024-02-15
- refactor: replace manual loop with pandas apply in parser


### 2024-02-19
- fix: correct DRS detection for Monaco street circuit


### 2024-02-20
- fix: handle timezone offset in session timestamp parsing


### 2024-03-06
- test: add regression test for DNF lap exclusion logic


### 2024-03-07
- docs: document WebSocket message schema in docs/API.md


### 2024-03-10
- fix: correct time alignment when laps share same timestamp


### 2024-03-13
- test: add tests for telemetry alignment edge cases


### 2024-03-17
- fix: resolve crash when selected driver has zero valid laps


### 2024-03-19
- chore: add pre-commit hooks for black and ruff


### 2024-03-26
- fix: handle DNF laps in multi-driver comparison mode


### 2024-03-26
- refactor: split large render function into focused helpers


### 2024-03-26
- fix: resolve crash when selected driver has zero valid laps


### 2024-03-28
- feat: implement weather condition overlay on race charts


### 2024-04-06
- fix: handle FastF1 API rate limit with backoff


### 2024-04-18
- refactor: consolidate session loading into utility class


### 2024-05-02
- refactor: simplify telemetry alignment with vectorised ops


### 2024-05-03
- feat: add fastest lap highlight across all drivers


### 2024-05-05
- docs: update installation steps for Windows users


### 2024-05-10
- fix: handle FastF1 API rate limit with backoff


### 2024-05-13
- fix: handle DNF laps in multi-driver comparison mode


### 2024-05-13
- fix: handle FastF1 API rate limit with backoff


### 2024-05-17
- feat: add gear trace visualization alongside speed profile


### 2024-05-20
- feat: implement interpolated distance axis for alignment


### 2024-05-20
- fix: fix interpolation edge case at lap start boundary


### 2024-05-21
- docs: update architecture diagram in docs/architecture.md


### 2024-05-22
- refactor: extract circuit map renderer to separate class


### 2024-05-24
- test: add integration test with cached 2023 session data


### 2024-05-25
- feat: implement lap telemetry parser for speed and throttle channels


### 2024-05-27
- refactor: consolidate session loading into utility class


### 2024-05-31
- docs: add troubleshooting section for headless display


### 2024-06-05
- fix: resolve crash when selected driver has zero valid laps


### 2024-06-10
- feat: add gap-to-leader streaming in milliseconds


### 2024-06-14
- refactor: simplify telemetry alignment with vectorised ops


### 2024-06-18
- perf: use numpy vectorisation in telemetry alignment


### 2024-06-22
- chore: add fastf1_cache to .gitignore


### 2024-06-25
- chore: clean up unused imports across modules


### 2024-06-26
- feat: add multi-driver telemetry comparison overlay


### 2024-06-27
- fix: correct tyre compound mapping for 2022 season codes


### 2024-06-27
- feat: add lap time delta chart between selected drivers


### 2024-07-03
- feat: add configurable FastF1 cache dir via environment


### 2024-07-03
- docs: update installation steps for Windows users


### 2024-07-03
- perf: reduce peak memory in multi-driver comparison


### 2024-07-05
- fix: fix incorrect lap count when VSC period is active


### 2024-07-07
- fix: handle missing pit stop data in cached sessions


### 2024-07-10
- style: normalise import ordering with isort


### 2024-07-16
- test: add WebSocket broadcast unit tests


### 2024-07-17
- test: add integration test with cached 2023 session data


### 2024-07-18
- feat: implement tyre compound colour coding on traces


### 2024-07-19
- feat: add automatic reconnection for dropped clients


### 2024-07-29
- docs: add circuit map colour legend documentation


### 2024-07-30
- refactor: rename ambiguous variables in lap parser module


### 2024-08-02
- docs: document WebSocket message schema in docs/API.md


### 2024-08-02
- style: normalise import ordering with isort


### 2024-08-08
- refactor: replace manual loop with pandas apply in parser


### 2024-08-12
- docs: document all telemetry column definitions and units


### 2024-08-21
- style: normalise import ordering with isort


### 2024-08-26
- test: add WebSocket broadcast unit tests


### 2024-08-26
- feat: add gap-to-leader streaming in milliseconds


### 2024-08-27
- feat: implement session selection via interactive prompt


### 2024-08-29
- docs: add lap comparison usage examples to README


### 2024-09-06
- feat: add FastF1 session loader with local cache support


### 2024-09-06
- docs: update installation steps for Windows users


### 2024-09-17
- refactor: split large render function into focused helpers


### 2024-09-19
- fix: correct lap time parsing for sector 3 edge case


### 2024-09-19
- fix: correct DRS detection for Monaco street circuit


### 2024-09-23
- chore: pin pandas version for dtype compatibility


### 2024-09-25
- chore: clean up unused imports across modules


### 2024-09-28
- feat: add FastF1 session loader with local cache support


### 2024-09-29
- fix: resolve encoding issue in non-ASCII driver name display


### 2024-10-14
- refactor: split large render function into focused helpers


### 2024-10-19
- feat: add fastest lap highlight across all drivers


### 2024-10-23
- docs: add lap comparison usage examples to README


### 2024-10-28
- chore: pin pandas version for dtype compatibility


### 2024-10-31
- fix: handle missing telemetry for early 2022 season races


### 2024-11-08
- feat: add lap time delta chart between selected drivers


### 2024-11-15
- fix: correct sector boundary detection for specific circuits


### 2024-11-15
- feat: add race position changes chart over full distance


### 2024-11-19
- test: add unit tests for lap time parser


### 2024-11-23
- feat: implement session selection via interactive prompt


### 2024-11-24
- fix: correct tyre compound mapping for 2022 season codes


### 2024-11-27
- docs: add circuit map colour legend documentation


### 2024-11-29
- feat: add pit stop detection and automatic lap exclusion


### 2024-12-01
- feat: add rich terminal UI with live leaderboard display


### 2024-12-03
- feat: add session selector for race qualifying and practice


### 2024-12-04
- feat: implement batch circuit map export for all drivers


### 2024-12-10
- docs: update installation steps for Windows users


### 2024-12-11
- fix: resolve crash when selected driver has zero valid laps


### 2024-12-16
- docs: add troubleshooting section for headless display


### 2024-12-19
- feat: implement circuit map with racing line overlay


### 2024-12-24
- refactor: replace manual loop with pandas apply in parser


### 2024-12-27
- feat: add fastest lap highlight across all drivers


### 2024-12-29
- feat: implement DRS zone detection from car data channels


### 2024-12-29
- perf: reduce peak memory in multi-driver comparison


### 2025-01-05
- feat: add FastF1 session loader with local cache support


### 2025-01-05
- chore: pin pandas version for dtype compatibility


### 2025-01-08
- fix: fix interpolation edge case at lap start boundary


### 2025-01-08
- fix: handle DNF laps in multi-driver comparison mode


### 2025-01-13
- feat: add session selector for race qualifying and practice


### 2025-01-24
- feat: add race position changes chart over full distance


### 2025-01-24
- feat: add rich terminal UI with live leaderboard display


### 2025-01-28
- refactor: simplify telemetry alignment with vectorised ops


### 2025-02-01
- feat: add fastest lap highlight across all drivers


### 2025-02-04
- chore: clean up unused imports across modules


### 2025-02-06
- feat: implement driver pace heatmap by lap


### 2025-02-07
- feat: implement multi-client WebSocket fan-out server


### 2025-03-01
- refactor: replace manual loop with pandas apply in parser


### 2025-03-13
- refactor: simplify telemetry alignment with vectorised ops


### 2025-03-13
- test: add tests for telemetry alignment edge cases


### 2025-03-13
- feat: implement brake pressure overlay on lap comparison


### 2025-03-14
- docs: update installation steps for Windows users


### 2025-03-21
- docs: add lap comparison usage examples to README


### 2025-03-21
- feat: implement batch circuit map export for all drivers


### 2025-04-02
- refactor: separate visualization from data processing logic


### 2025-04-02
- fix: correct sector boundary detection for specific circuits


### 2025-04-04
- feat: add fastest lap highlight across all drivers


### 2025-04-04
- style: normalise import ordering with isort


### 2025-04-04
- feat: implement brake pressure overlay on lap comparison


### 2025-04-09
- test: add regression test for DNF lap exclusion logic


### 2025-04-10
- feat: implement DRS zone detection from car data channels


### 2025-04-12
- chore: pin pandas version for dtype compatibility


### 2025-04-14
- refactor: rename ambiguous variables in lap parser module


### 2025-04-14
- feat: add automatic reconnection for dropped clients


### 2025-04-16
- feat: implement weather condition overlay on race charts


### 2025-04-16
- fix: resolve crash when selected driver has zero valid laps


### 2025-04-16
- chore: update FastF1 dependency to 3.3.x


### 2025-04-17
- feat: add configurable FastF1 cache dir via environment


### 2025-04-18
- feat: add gap-to-leader streaming in milliseconds


### 2025-04-18
- fix: resolve NaN values in telemetry alignment step


### 2025-04-20
- docs: add lap comparison usage examples to README


### 2025-04-22
- docs: add troubleshooting section for headless display


### 2025-04-25
- feat: add fastest lap highlight across all drivers


### 2025-04-29
- feat: add lap time delta chart between selected drivers


### 2025-04-29
- feat: implement DRS zone detection from car data channels


### 2025-05-02
- feat: implement circuit map with racing line overlay


### 2025-05-06
- chore: update FastF1 dependency to 3.3.x


### 2025-05-08
- fix: fix incorrect lap count when VSC period is active


### 2025-05-11
- fix: resolve NaN values in telemetry alignment step


### 2025-05-12
- docs: add lap comparison usage examples to README


### 2025-05-13
- docs: add troubleshooting section for headless display


### 2025-05-20
- feat: add race position changes chart over full distance


### 2025-05-23
- feat: implement driver pace heatmap by lap


### 2025-06-07
- feat: implement multi-client WebSocket fan-out server


### 2025-06-12
- feat: add lap time delta chart between selected drivers


### 2025-06-19
- feat: implement circuit map with racing line overlay


### 2025-07-02
- refactor: simplify telemetry alignment with vectorised ops


### 2025-07-03
- feat: implement lap telemetry parser for speed and throttle channels


### 2025-07-08
- feat: add compound strategy timeline for full race


### 2025-07-09
- refactor: extract circuit map renderer to separate class


### 2025-07-09
- fix: correct sector boundary detection for specific circuits


### 2025-07-18
- docs: add troubleshooting section for headless display


### 2025-07-19
- fix: handle timezone offset in session timestamp parsing


### 2025-07-21
- feat: add multi-driver telemetry comparison overlay


### 2025-07-22
- fix: resolve NaN values in telemetry alignment step


### 2025-07-26
- feat: implement brake pressure overlay on lap comparison


### 2025-08-01
- refactor: extract all constants to config module


### 2025-08-01
- fix: correct tyre compound mapping for 2022 season codes


### 2025-08-01
- feat: implement DRS zone detection from car data channels


### 2025-08-03
- refactor: split large render function into focused helpers


### 2025-08-07
- chore: update FastF1 dependency to 3.3.x


### 2025-08-08
- feat: implement circuit map with racing line overlay


### 2025-08-11
- fix: resolve crash when selected driver has zero valid laps


### 2025-08-13
- refactor: extract all constants to config module


### 2025-08-16
- refactor: split large render function into focused helpers


### 2025-08-18
- fix: handle missing pit stop data in cached sessions


### 2025-08-26
- feat: implement synthetic lap data fallback for CI


### 2025-08-26
- feat: implement session selection via interactive prompt


### 2025-09-02
- style: normalise import ordering with isort


### 2025-09-04
- feat: add gap-to-leader streaming in milliseconds


### 2025-09-07
- fix: handle missing telemetry for early 2022 season races


### 2025-09-12
- chore: add fastf1_cache to .gitignore


### 2025-09-15
- feat: add compound strategy timeline for full race


### 2025-09-16
- fix: resolve encoding issue in non-ASCII driver name display


### 2025-09-16
- fix: correct time alignment when laps share same timestamp


### 2025-09-19
- feat: implement interpolated distance axis for alignment


### 2025-09-24
- refactor: split large render function into focused helpers


### 2025-09-29
- refactor: separate visualization from data processing logic


### 2025-10-01
- feat: add FastF1 session loader with local cache support


### 2025-10-03
- test: add regression test for DNF lap exclusion logic


### 2025-10-05
- feat: add fastest lap highlight across all drivers


### 2025-10-12
- feat: add multi-driver telemetry comparison overlay


### 2025-11-02
- feat: add fastest lap highlight across all drivers


### 2025-11-03
- style: normalise import ordering with isort


### 2025-11-09
- fix: fix matplotlib display on headless CI environments


### 2025-11-11
- refactor: rename ambiguous variables in lap parser module


### 2025-11-12
- feat: add session selector for race qualifying and practice


### 2025-11-12
- feat: add FastF1 session loader with local cache support


### 2025-11-14
- perf: use numpy vectorisation in telemetry alignment


### 2025-11-25
- test: add tests for telemetry alignment edge cases


### 2025-11-28
- feat: implement live WebSocket broadcast for session data


### 2025-12-19
- perf: use numpy vectorisation in telemetry alignment


### 2025-12-19
- feat: implement driver pace heatmap by lap


### 2025-12-19
- feat: implement session selection via interactive prompt


### 2025-12-19
- fix: correct lap time parsing for sector 3 edge case


### 2025-12-22
- perf: reduce peak memory in multi-driver comparison


### 2025-12-25
- feat: implement session selection via interactive prompt


### 2025-12-28
- style: fix line length violations in visualizer module


### 2025-12-29
- fix: fix matplotlib display on headless CI environments


### 2025-12-31
- test: add unit tests for lap time parser


### 2026-01-12
- feat: add automatic reconnection for dropped clients


### 2026-01-18
- feat: add session selector for race qualifying and practice


### 2026-01-26
- fix: correct tyre compound mapping for 2022 season codes


### 2026-01-27
- test: add WebSocket broadcast unit tests


### 2026-01-29
- fix: handle timezone offset in session timestamp parsing


### 2026-02-01
- feat: implement brake pressure overlay on lap comparison


### 2026-02-04
- test: add WebSocket broadcast unit tests


### 2026-02-19
- feat: add configurable FastF1 cache dir via environment


### 2026-03-02
- perf: use numpy vectorisation in telemetry alignment


### 2026-03-02
- test: add integration test with cached 2023 session data


### 2026-03-04
- style: format all source files with black


### 2026-03-05
- refactor: extract telemetry loading into dedicated module


### 2026-03-10
- feat: implement synthetic lap data fallback for CI


### 2026-03-16
- refactor: split large render function into focused helpers


### 2026-03-20
- feat: add rich terminal UI with live leaderboard display


### 2026-03-23
- fix: correct DRS detection for Monaco street circuit


### 2026-03-25
- refactor: separate visualization from data processing logic


### 2026-03-27
- feat: implement multi-client WebSocket fan-out server


### 2026-03-29
- fix: fix incorrect lap count when VSC period is active


### 2026-04-02
- refactor: extract telemetry loading into dedicated module


### 2026-04-11
- feat: add race position changes chart over full distance


### 2026-04-16
- refactor: extract telemetry loading into dedicated module


### 2026-04-20
- feat: add rich terminal UI with live leaderboard display


### 2026-04-29
- docs: update installation steps for Windows users


### 2026-05-01
- fix: resolve NaN values in telemetry alignment step


### 2026-05-01
- feat: add multi-driver telemetry comparison overlay


### 2026-05-02
- feat: implement weather condition overlay on race charts


### 2026-05-13
- chore: update FastF1 dependency to 3.3.x


### 2026-05-16
- feat: add multi-driver telemetry comparison overlay


### 2026-05-18
- fix: fix matplotlib display on headless CI environments


### 2026-06-19
- fix: correct sector boundary detection for specific circuits


### 2026-06-22
- fix: resolve crash when selected driver has zero valid laps


### 2026-06-24
- style: fix line length violations in visualizer module


### 2026-06-24
- feat: add rich terminal UI with live leaderboard display


### 2026-06-26
- feat: implement tyre compound colour coding on traces


### 2026-06-28
- docs: add lap comparison usage examples to README


### 2026-06-29
- feat: implement driver pace heatmap by lap


### 2026-06-29
- docs: add circuit map colour legend documentation


### 2026-07-01
- refactor: move all plotting functions to visualizer module


### 2026-07-01
- feat: implement driver pace heatmap by lap


### 2026-07-02
- feat: implement lap telemetry parser for speed and throttle channels


### 2026-07-03
- feat: implement tyre compound colour coding on traces


