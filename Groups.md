The concept of groups allow customizing configuration (and therefore metrics) to be used for a group of sites. In other words, a custom set of metrics can be defined for each group.

## Configuration

Configuration might look like this:

```
Config::set('GROUPS', [
    //The key is the group's name (machine name). Each group config is its own array
    'default' => [
        //define custom metrics with with the 'METRICS' key, contents of this array match the 'PLUGINS' configuration option, but can only contain 'metric' plugins. Other plugins such as authentication or themes are applied to all groups.
        'METRICS' => [
            'metric_w3c_html' => array(
                'weight' => 20,
                //'service_url' => 'https://validator.unl.edu/check',
            ),
        ]
    ],
    'unl' => [
        //The MATCHING key is an array of regex to match against the base_url of sites. first group to match a base url wins.
        'MATCHING' => [
            SiteMaster\Core\Registry\GroupHelper::generateDomainRegex('unl.edu')
        ],
        'SITE_PASS_FAIL' => false,
        'SCAN_PAGE_LIMIT' => 5,
        'METRICS' => [
            'unl' => array(
                'weight' => 40,
            ),
            'metric_links' => array(
                'weight' => 20,
            ),
            'metric_w3c_html' => array(
                'weight' => 20,
            ),
            'metric_axe' => [
                'weight' => 20
            ],
        ]
    ],
    'nebraska_central' => [
        'MATCHING' => [
            SiteMaster\Core\Registry\GroupHelper::generateDomainRegex('nebraska.edu')
        ],
        'SITE_PASS_FAIL' => false,
        'SCAN_PAGE_LIMIT' => 5,
        'METRICS' => [
            'metric_links' => array(
                'weight' => 20,
            ),
            'metric_w3c_html' => array(
                'weight' => 20,
            ),
            'metric_axe' => [
                'weight' => 0
            ],
        ]
    ]
]);
```

The groups is also stored in the `sites` database table. The script `scripts/update_groups` will compare all sites against the regex for the group (as long as `sites.groups_is_overridden` is equal to `'NO'`).

## Manual Overrides

There may be cases where we want to force a site into a certain group. To accomplish this, we can edit the group in the database `sites.group_name` and set `sites.groups_is_overridden` to `'YES'`.

## Queues and Daemons

The queue and daemon still run against all groups, so in the future it might be good to add functionality to run a queue and daemon for each group to increase the number of scans that can be performed at any given time.