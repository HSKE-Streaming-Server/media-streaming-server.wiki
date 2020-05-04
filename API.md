## `get` http://serveradress

`response`: Website

<br>
<br>

---

<br>
<br>

## `post` http://serveradress/authenticate

`body`:

```
{
	'type':string
	'data':{
		'token':string,
			or
		'username':string,
		'password':string
	}
}
```

> type = 'login' if new login with user credentials, 'token' if cookie verification

`response`: 

```
{
	'success':bool,
	'userdata':{
		'username':string,
                'token':string,
		...
	}
}
```

<br>
<br>

---

<br>
<br>

## `post` http://serveradress/source

`body`:

```
{
	'type':string
}
```

> type = video, music, etc...

`response`: 

```
{
	'sources':[{
		'id':string,
		'name':string,
		'image':string,
		'type':string,
		'description':string,
		...
	}]
}
```

<br>
<br>

---

<br>
<br>

## `post` http://serveradress/media

`body`:

```
{
	'source': string
}
```

> source = ZDF, DMAX, etc...


`response`: 

```
{
	'media':[{
		'id':string, (GUID)
		'name':string,
		'image':string,
		'type':string,
		'description':string,
		...
	}]
}
```

<br>
<br>

---

<br>
<br>


## `post` http://serveradress/stream


`body`:

```
{
	'streamid': string, (GUID)
	'settings': {
		'video': number, (Preset-ID)
		'audio': number  (Preset-ID)
	}
}
```

`response`: 

```
{
	'streamlink': string,
	'actual-settings': {
		'video': number, (preset-ID)
		'audio': number  (preset-ID)
	}
}
```

> Want to get stream settings back, if wanted settings arent suppported


<br>
<br>

---

<br>
<br>


## `get` http://serveradress/presets


`response`:

```
{
	'videoPreset':[{
		'presetID': number, 
                'displayName':string,
		'resolution-x': number, 
		'resolution-y': number, 
		'bitrate': number
		...}],
	'audioPreset':[{
		'presetID': number,
                'displayName':string, 
		'bitrate': number 
		...}]
}
```

