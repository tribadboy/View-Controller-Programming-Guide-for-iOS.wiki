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
* <=> Targetting.publisher_platforms  
&emsp;&emsp;&emsp;(eg: facebook, instagram, messenger, audience_network ...)
* <=> Targetting.facebook_positions   
&emsp;&emsp;&emsp;(eg: feed, right_hand_column, instant_article ...)
* <=> Targetting.instagram_positions  
&emsp;&emsp;&emsp;(eg: stream, story)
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
> eg: AdCreative  
&emsp;&emsp;&emsp;&emsp;{ name, object_story_spec }  
&emsp;&emsp;AdCreativeObjectStorySpec   
&emsp;&emsp;&emsp;&emsp;{ page_id, link_data }  
&emsp;&emsp;AdCreativeLinkData  
&emsp;&emsp;&emsp;&emsp;{ link, message, image_hash, caption, description, call_to_action }  
&emsp;&emsp;AdCreativeLinkDataCallToAction    
&emsp;&emsp;&emsp;&emsp;{
        'type':'SIGN_UP',
        'value': {
            'lead_gen_form_id': form_id,
        },
        ...
    }
#### Call To Action <=> AdCreative.call_to_action 
## 2.3.1 Duplicate Audience
#### Audience
* <=> AdSet.Field.Target
eg:
* Targeting.Field.geo_locations: { 'countries': ['China'], }
* Targeting.Field.genders: [1] 0,1,2
* Targeting.Field.age_min: 18
* Targeting.Field.age_max: 65
* Targeting.Field.exclusions:
* Targeting.Field.interests:
* Targeting.Field.education_statuses: ['HIGH_SCHOOL','HIGH_SCHOOL']
* Targeting.Field.locales: 5 (German)
* Query <=> TargetingSearch
## 2.4 Preview
* None
## 2.5 Bid
* Bid Amount <=> AdSet.bid_amount
* Budget <=> AdSet.lifetime_budget/AdSet.daily_budget
* Time <=> AdSet.start_time AdSet.end_time
* Ad Scheduling <=> AdSet.adset_schedule 
>     eg: `[ {  'start_minute': 540,  'end_minute': 720,  'days': [1, 2, 3, 4, 5],  }, ]`
## 3 Test List
* Status <=> Campaign.status ( 'ACTIVE', 'PAUSED' , 'DELETED' ,'ARCHIVED' )  
* Clicks <=> clicks(Campaign, AdSet)
* CTR <=> ctr(Campaign, AdSet)
* Spend <=> spend(Campaign, AdSet)
## 3.1 Test Details - Data
* Date <=> time_ranges (eg: list<{'since':YYYY-MM-DD,'until':YYYY-MM-DD}>)  
&emsp;&emsp;<=> date_start, date_stop
* Impressions <=> impressions
* CPC <=> cpc
* Lead data/Lead Conv/Leads CPA/Pixel ... <=> ?
## 3.4 Test Details - Test File
* Actions <=> AdCreative.CallToActionType  
eg: Learn More <=> AdCreative.CallToActionType.learn_more
## 4.1 Manage Accounts
FB user <=> User => AdAccount => AdAccountUser => Role & Permission  
&emsp;&emsp;&emsp;<=>access_token



