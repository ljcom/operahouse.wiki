# Format:
## Url format: (url)/ophcore/api/msg_autosuggest.aspx?code=(code)&guid=(guid)&colkey=(colkey)&hostguid=(hostguid)

## Mode: autosuggest (default) and token

## Parameter:
* wf1value: value of where field 1
* wf2value: value of where field 2
* nbRow: default: 20
* search/q: search text
* defaultValue: ??
* page: default 1

## Example Autosuggest:
`{"results": [{"id":"C872CE5B-9F5F-4A4F-B72C-EEB56943382F","text":"Aerobic Pagi"},{"id":"27A55969-D00A-435D-8C16-32DDCD7F34C2","text":"Yoga Class"}],"more":false}`

## Example Token:
`[{"id":"C872CE5B-9F5F-4A4F-B72C-EEB56943382F","name":"Aerobic Pagi"},{"id":"27A55969-D00A-435D-8C16-32DDCD7F34C2","name":"Yoga Class"}]`