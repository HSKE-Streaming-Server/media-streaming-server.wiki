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
	'token':string
}
```

`response`: 

```
{
	'success':bool,
	'userdata':{
		'username':string
	}
}
```

<br>
<br>

---

<br>
<br>

## `post` http://serveradress/login

`body`:

```
{
	'username':string,
	'password':string
}
```

`response`: 

```
{
	'success':bool,
	'userdata':{
                'token':string
	}
}
```

<br>
<br>


## `post` http://serveradress/logout

`body`:

```
{
	'token':string,
}
```

`response`: 

```
{
	'success':bool,
}
```
---

<br>
<br>

## `post` http://serveradress/categories

`body`:

```
{
	'token':string,
}
```

`response`: 

```
[
    "category1", "category2", ...
]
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
        'token': string
	'category': string
}
```

> source = ZDF, DMAX, Television, Radio, etc...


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
        'token': string
	'streamid': string, (GUID)
	'settings': {
		'VideoPresetId': number, (Preset-ID)
		'AudioPresetId': number  (Preset-ID)
	}
}
```

`response`: 

```
{
	'stream_link': string,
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


## `post` http://serveradress/presets

`body`:

```
{
	'token':string,
}
```

`response`:

```
{
	'videoPreset':[{
		'presetID': number, 
                'displayName':string,
		'resolutionX': number, 
		'resolutionY': number, 
		'bitrate': number
		...}],
	'audioPreset':[{
		'presetID': number,
                'displayName':string, 
		'bitrate': number 
		...}]
}
```
<br>
<br>

## `post` http://serveradress/keepalive

`body`:

```
{
        'token': string
	'audiopreset': number, (preset-ID)
	'videopreset': number, (preset-ID)
	'transcodedVideoUri': string, (.mpd path)

}
```

`response`: 

```
{
	
}
```

<br>
<br>

---

<br>
<br>

## `post` http://serveradress/detail

`body`:

```
{
        'token': string
	'streamId': string
}
```


`response`: 

```
{
	'id':string, (GUID)
	'name':string,
	'image':string,
	'type':string,
	'description':string,
	...
}
```
