Transformation service to convert Dublin Core metadata into DPLA MAPv4 JSON-LD.

## Transformation map

| MAPv4 field | Element | pymods method call | Notes |
| --- | --- | --- | --- |
| sourceResource.alternative | _none_  | _none_  |  |
| sourceResource.collection | _none_ | _none_ |  |
| sourceResource.contributor | `dc:contributor` | `.get_element('.//{0}contributor'.format(dc))` | Split on `;` delimiter |
| sourceResource.creator | `dc:creator` | `.get_element('.//{0}creator'.format(dc))` | Split on `;` delimiter |
| sourceResource.date | `dc:date` | `.get_element('.//{0}date'.format(dc))` | Copied to both `begin` and `end` attributes of sR.date |
| sourceResource.description | `dc:description` | `.get_element('.//{0}description'.format(dc))` | Split on `;` delimiter |
| sourceResource.extent | _none_ | _none_ |  |
| sourceResource.format | `dc:format` | `.get_element('.//{0}format'.format(dc))` |  |
| sourceResource.genre | _none_ | _none_ |  |
| sourceResource.identifier | `dc:identifier` | `.get_element('.//{0}identifier'.format(dc))` | Regular expression to catch dPanther PURLs as `PURL_match` variable |
| sourceResource.language | `dc:language` | `.get_element('.//{0}language'.format(dc))` | Element text length used to determine whether to use `name` or `iso_639_3` attribute |
| sourceResource.place | `dc:coverage` | `.get_element('.//{0}coverage'.format(dc))` |  |
| sourceResource.publisher | `dc:publisher` | `.get_element('.//{0}publisher'.format(dc))` |  |
| sourceResource.relation | _none_ | _none_ |  |
| sourceResource.isReplacedBy | _none_ | _none_ |  |
| sourceResource.replaces | _none_ | _none_ |  |
| sourceResource.rights | `dc:rights` | `.get_element('.//{0}rights'.format(dc))` |  |
| sourceResource.subject | `dc:subject` | `.get_element('.//{0}subject'.format(dc))` | Split on `;` delimiter and `( lcsh )` removed from text |
| sourceResource.title | `dc:title` | `.get_element('.//{0}title'.format(dc))` |  |
| sourceResource.type | `dc:type` | `.get_element('.//{0}type'.format(dc))` | Split on `;` delimiter |
| webResource.fileFormat | _none_ | _none_ |  |
| aggregation.dataProvider | _none_ | _none_ | Imported variable defined in `citrus_config.CONFIG_DICT` |
| aggregation.intermediateProvider | _none_ | _none_ |  |
| aggregation.isShownAt | _none_ | _none_ | Value of `PURL_match` captured from parsing `dc:identifier`s |
| aggregation.preview | _none_ | _none_ | Returned value of `citrus.assets.thumbnail_service` |
| aggregation.provider | _none_ | _none_ | Imported variable defined in `citrus_config.PROVIDER` |