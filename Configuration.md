In your configuration directory are 4 different things to configure: 

- bot settings: botconfig.properties
- geofences: geofences.txt
- channel/group settings: all group\*.txt - files
- message-layout: dts.json

# Bot settings

Mainly settings to connect your bot to telegram and your database, but also some possibilities to change your bot's behavior.

Example:
```

# telegram bot:

standard.botname=<your-bot-name>
# bot token:
standard.bottoken=123456789:AAAA-xxxxxxxxxxxxxxxxxxxxxxxx

# Path to log files
#standard.pathToLogs=./

# Database for pogorobot (postgres or mysql):

# postgresql
#standard.jdbcurl=jdbc:postgresql://localhost:5432/telegramdb
#standard.controllerdbclass=org.postgresql.Driver
#standard.hibernate-dialect=org.hibernate.dialect.PostgreSQL9Dialect

# mysql
standard.hibernate-dialect=org.hibernate.dialect.MySQL5Dialect
standard.jdbcurl=jdbc:mysql://localhost:3306/telegramdb
standard.controllerdbclass=com.mysql.jdbc.Driver

# database user and password
standard.user=<your-db-user>
standard.password=<your-db-secret>

# to generate new database structure set to true
standard.generateDdl=false

# Duration of raids (if it's changing like before)
standard.raidtime=45

# Enable/disable different message-settings
standard.alternativeStickers=false
standard.showStickers=true
standard.showLocation=true
standard.enableWebPagePreview=true
standard.showRaidStickers=false
standard.showRaidLocation=false
standard.enableRaidWebPagePreview=true

# standard.debug=false

```

# Geofences

You have the possibility, to create different areas that can be used later in filters of channels/groups and users. So it directly affects the possibilities of area-filters in personal bot mode for your users.

Syntax/Example:
```
[Area 1]
1.13435643,2.34255523
1.13435641,2.34253411
1.13435640,2.34252134
1.13435603,2.34250045
...

[Area 2]
2.13435643,3.34255514
2.13435641,3.34253443
2.13435640,3.34252112
2.13435603,3.34250045
...
```

# Channel/Group - filters

There are many different possibilities, to create your own filterset for your channels. Main reason for errors on startup are these group\*.txt files. For configuration of channels/groups see [Channel/Group-filters]()

# Message layout

In dts.json it is possible to create your own format for your messages. You can define texts for messages of mons with iv, mons without iv, raids and eggs. 

See the possible variables you can use and possibilities of telegram markdown syntax (and it doesn't  matter if you use {{...}} or {{{...}}}):
```
{{id}}         | id of pokemon
{{name}}       | name of pokemon
{{gender}}     | gender-symbol of pokemon
{{level}}      | level of pokemon
{{tthm}}       | minutes before disappearing
{{tths}}       | minutes before disappearing
{{googlemap}}  | google-url with lat/lon
{{applemap}}   | apple-url with lat/lon
{{clockEmoji}} | emoji with clock 
{{raidtitle}}  | used for display Raid title depending from level (Level 6 will be "Mega-Raid", and below "Raid Level {{level}})
```
Example:
```

{
	"monster": {
		"text": "*#{{id}} {{name}} {{gender}}*, L {{level}}, {{cp}} WP, {{iv}}%, {{atk}} / {{def}} / {{sta}}. Ende: {{time}}, {{clockEmoji}} Noch {{tthm}}m {{tths}}s {{weatherEmoji}} {{form}} {{costume}}",
		"color": "{{ivcolor}}",
		"icon_url": "{{{imgurl}}}",
		"description": "\n  [Google Maps]({{{mapurl}}})  {{globeEmoji}}   [Apple Maps]({{{applemap}}})"
	},
	"monsterNoIv": {
		"color": "{{color}}",
		"text": "*#{{id}} {{name}} {{gender}}* Ende: {{time}}, {{clockEmoji}} Noch {{tthm}}m {{tths}}s ",
		"icon_url": "{{{imgurl}}}",
		"description": "\n  [Google Maps]({{{googlemap}}}) {{globeEmoji}} [Apple Maps]({{{applemap}}})"
	},
	"raid": {
		"text": "*{{raidtitle}} - {{name}}* {{clockEmoji}} {{begin}} - {{end}} {{weatherEmoji}} \n[{{gymname}}]({{{imgurl}}}){{flagemoji}}",
		"description": "\n{{globeEmoji}} [Google Maps]({{{mapurl}}})     {{pushpinEmoji}} [Apple Maps]({{{applemap}}})",
		"color": "{{color}}",
		"url": "{{{mapurl}}}",
		"icon_url": "{{{imgurl}}}"
	},
	"egg": {
		"text": "*Raid Level {{level}} - {{name}}* {{clockEmoji}} {{begin}} - {{end}} {{weatherEmoji}}\n[{{gymname}}]({{{imgurl}}})",
		"description": "\n{{globeEmoji}} [Google Maps]({{{mapurl}}})     {{pushpinEmoji}} [Apple Maps]({{{applemap}}})",
		"color": "{{color}}",
		"url": "{{{mapurl}}}",
		"icon_url": "{{{imgurl}}}"
	},
	"quest": {
		"simple": {
			"text": " {{questType}}, {{conditions}}, {{reward}} {{flagemoji}} {{lat}}, {{lon}} {{addr}",
			"description": "[Google Maps]({{{mapurl}}}) | [Apple Maps]({{{applemap}}})",
			"url": "{{{mapurl}}",
			"icon_url": "{{{imgurl}}}"
		},
		"short": {
			"text": "Conditions: {{conditions}} \nReward:  {{reward}}",
			"description": "[Google Maps]({{{mapurl}}}) | [Apple Maps]({{{applemap}}})",
			"name": " {{questType}}, {{lat}}, {{lon}} {{addr}",
			"url": "{{{mapurl}}",
			"icon_url": "{{{imgurl}}}"
		},
		"pokestop_google_monster": {
			"text": "{{questType}}, {{flagemoji}} {{lat}}, {{lon}} {{addr}} \n Pokestop Name: {{name}}",
			"url": "{{{mapurl}}}",
			"description": "Conditions: {{conditions}} \nReward:  {{reward}} {{monsterNames}} \n[Google Maps]({{{mapurl}}}) | [Apple Maps]({{{applemap}}})",
			"thumbnail": {
				"url": "{{{imgurl}}}"
			}
		},
		"pokestop_apple_monster": {
			"text": "{{questType}}, {{flagemoji}} {{lat}}, {{lon}} {{addr}} \n Pokestop Name: {{name}}",
			"url": "{{{applemap}}}",
			"description": "Conditions: {{conditions}} \nReward:  {{reward}} {{monsterNames}} \n[Google Maps]({{{mapurl}}}) | [Apple Maps]({{{applemap}}})",
			"thumbnail": {
				"url": "{{{imgurl}}}"
			},
			"image": {
				"url": "{{{url}}}"
			}
		},
		"pokestop_candy": {
			"text": "{{questType}}, {{flagemoji}} {{lat}}, {{lon}} {{addr}} \n Pokestop Name: {{name}}",
			"url": "{{{mapurl}}}",
			"description": "Conditions: {{conditions}} \nReward:  {{reward}} {{candyAmount}} {{candyEmoji}} \n[Google Maps]({{{mapurl}}}) | [Apple Maps]({{{applemap}}})",
			"thumbnail": {
				"url": "{{{url}}}"
			},
			"image": {
				"url": "{{{imgurl}}}"
			}
		}
	}
}

```