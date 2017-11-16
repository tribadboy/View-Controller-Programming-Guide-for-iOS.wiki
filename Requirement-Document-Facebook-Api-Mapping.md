# Requirement Document Facebook Api Mapping
### Format 
Document Word <=> Facebook Api (Object[.Field])
### Version
###### Requirement Document ver 1115
###### Python SDK facebookads v2.11

***

## 2.1 Test Create
#### Ad Account <=> AdAccount
#### Marketing Objective <=> Campaign.objective
* Traffic <=> Campaign.Objective.link_clicks
* Lead Generation <=> Campaign.Objective.lead_generation
#### Devices  <=> Targetting.device_platforms
* Mobile <=> Targetting.DevicePlatforms.mobile
* Desktop <=> Targetting.DevicePlatforms.Desktop
#### Platform 
* <=> Targetting.publisher_platforms  (eg: facebook, instagram, messenger, audience_network ...)
* <=> Targetting.facebook_positions   (eg: feed, right_hand_column, instant_article ...)
* <=> Targetting.instagram_positions  (eg: stream, story)
## 2.2 Ad Design
#### Page <=> Page
#### Headlines <=> AdCreative.Title
#### Ad Texts <=> AdCreative.Body
#### Media
* <=> AdImage (AdCreative.image_hash)
* <=> AdVideo (AdCreative.video_id)
#### URLs <=> ?
#### Link Description <=> ?
#### Display Link <=> ?
#### Lead Form 
* <=> Lead
* <=> LeadGenForm
* <=> LeadGenQuestion
* <=> ...
#### Call To Action <=> AdCreative.call_to_action 
## 2.3.1 Duplicate Audience
#### Audience
* <=> AdSet.Field.Target
eg:
* Targeting.Field.geo_locations: { 'countries': ['China'], }
* Targeting.Field.genders: [1] 0,1,2
* Targeting.Field.age_min: 18
* Targeting.Field.age_max: 65
* Targeting.Field.exclusinos:
* Targeting.Field.interests:
* Targeting.Field.education_statuses: ['HIGH_SCHOOL','HIGH_SCHOOL']
* Language <=> ?
* Query <=> TargetingSearch
## 2.4 Preview

