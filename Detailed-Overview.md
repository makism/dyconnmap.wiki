#### Top level modules

| module          | status¹ | tests | example | doc status²  | comments |
|-----------------|--------|-------|---------|-------------|----------|
| analytic_signal | stable | ✗     | ✗       | full        |          |
| bands           | stable | ✗     | ✗       | full        |          |
| fc_microstates  | dev    | ✗     | ✗       | none        | needs implementation details?   | 
| tvfcgs          | stable | ✓     | ?       | none        |          | 


¹status: dev → testing → stable

²doc status: none → partial (implies code or algorithm documentation) → full




#### Sub modules

| module            |  class             | status¹ | tests | example | doc status²  | comments |
|-------------------|:-------------------|---------|-------|---------|-------------|----------|
| cluster           |                    |         |       |         |             |          |
|                   | cluster            | dev     | ✗     | ✗       | none        |          |
|                   | dmatrix            | dev     | ✗     | ✗       | none        | probably will be removed |
|                   | mng                | stable  | ✓     | ✗       | partial     |          |
|                   | ng                 | stable  | ✓     | ✗       | full        |          |
|                   | oving              | dev     | ✗     | ✗       | none        | future release      |
|                   | som                | stable  | ✓     | ✗       | partial     | code needs cleanup  |
|                   | som_               |         |       |         |             | ~~will be removed~~ |
|                   | umatrix            | dev     | ✓     | ✗       | none        | <ul><li>code needs cleanup</li><li>move to plot module</li></ul> |
| fc_estimators     |                    |         |       |         |             |          |
|                   | aec                | testing | ✗   | ✗       | full        |          |
|                   | coherence          | testing | ✗   | ✗       | partial     |          |
|                   | dpli               | testing | ✗   | ✗       | partial     |          |
|                   | esc                | testing | ✗   | ✗       | partial     |          |
|                   | glm                | testing | ✗   | ✗       | partial     |  |
|                   | icoherence         | dev     | ✗   | ✗       | none        |          |
|                   | iplv               | testing | ✗   | ✗       | partial     |          |
|                   | mi                 | testing | ✗   | ✗       | partial     |          |
|                   | mui                | dev     | ✗   | ✗       | partial     |          |
|                   | nesc               | testing | ✗   | ✗       | partial     |          |
|                   | pac                | testing | ✗   | ✗       | partial     |          |
|                   | pcoh               | testing | ✗   | ✗       | partial     |          |
|                   | pec                | testing | ✗   | ✗       | partial     |          |
|                   | pli                | stable  | ✗     | ✗      | full        |          |
|                   | plv                | stable  | ✗     | ✗      | full        |          |
|                   | si                 | dev     | ✗     | ✗      | none        | future release |
|                   | sl                 | dev     | ✗     | ✗      | none        | future release |
|                   | wpli               | testing | ✗     | ✗      | none        |          |
| helper            |                    |         |       |         |             |          |
|                   | joint_hist         | stable  | ✗     | ✗      | none        | code needs cleanup |
|                   | rtest              |         |        |        |             | will be removed |
| io                |                    |         |       |         |             |          |
|                   | CTC                | testing | ✗     | ✗       | partial     |          |
|                   | PRT                | dev     | ✗     | ✗       | none        |          |
| microstates       |                    |        |       |         |             |          |
|                   | gdi                | stable  | ✗     | ✗      | partial        |          |
|                   | gev                | dev    | ✗     | ✗      | none        | we don't need it right now |
|                   | gfp                | stable  | ✗     | ✗      | partial    |          |
|                   | gmd                | dev    | ✗     | ✗      | none        | we don't need it right now |
|                   | microstates        | testing| ✗     | ✗      | partial     | we use k-means |
|                   | ms_cluster         | dev    | ✗     | ✗      | none        | we don't need it right now |
|                   | smoothL            | dev    | ✗     | ✗      | none        |          |
| plot              |                    |        |       |         |             |          |
|                   | eeg_chan_locs      |        |       |         |             |          |
|                   | states_transition  |        |       |         |             |          |
|                   | topoplot           |        |       |         |             |          |
|                   | topoplot_helper    |        |       |         |             |          |
|                   | volume_conduction  |        |       |         |             |          |
| sim_models        |                    |        |       |         |             |          |
|                   | maniken            | stable | ✗     | ✗       | none        |          |
| ts                |                    |        |       |         |             |          |
|                   | embed_delay           | stable     | ✗     | ✗       | partial        |          |
|                   | fisher_z           | stable     | ✗     | ✗       | partial        |          |
|                   | fished_score           | stable     | ✗     | ✗       | partial        |          |
|                   | ordinal_pattern_similarity           | stable     | ✗     | ✗       | partial        |
|                   | permutation_entropy           | stable     | ✗     | ✗       | partial        |
|                   | rr_order_patterns           | stable     | ✗     | ✗       | partial        | 
|                   | sampen             | stable     | ✗     | ✗       | partial        |          |
|                   | aaft               | dev     | ✗     | ✗       | none        |          |
|                   | embed_delay        | dev     | ✗     | ✗       | none        |          |
|                   | fdr                | dev     | ✗     | ✗       | none        |          |
|                   | phase_rand         | dev     | ✗     | ✗       | none        |          |
|                   | surrogate_analysis | dev     | ✗     | ✗       | none        |          |
|                   | surrogates | dev     | ✗     | ✗       | none        |          |
|                   | ste | dev     | ✗     | ✗       | none        |          |
|                   | teager_energy | dev     | ✗     | ✗       | none        |          |



¹status: dev → testing → stable

²doc status: none → partial (implies code or algorithm documentation) → full

