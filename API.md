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
	'source':string
}
```

> source = ZDF, DMAX, etc...


`response`: 

```
{
	'media':[{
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


## `post` http://serveradress/stream


`body`:

```
{
	'streamid':string.
	'settings':{
		'resolution':{
			'x':number,
			'y':number
		},
		'bitrate':number
	}
}
```

`response`: 

```
{
	'streamlink':string.
	'settings':{
		'resolution':{
			'x':number,
			'y':number
		},
		'bitrate':number
	}
}
```

> Want to get stream settings back, if wanted settings arent suppported