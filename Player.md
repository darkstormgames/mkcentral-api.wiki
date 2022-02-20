# Class
## Constructor
```js
new Player(playerData: string | any);
```

## Properties

### BanReason?

Type: `string | null`

### City?

Type: `string | null`

### CountryCode

Type: `string`

### CountryName

Type: `string`

### CurrentTeam?

Type: <code><a href="https://github.com/darkstormgames/mkcentral-api/wiki/Player.CurrentTeam">Player.CurrentTeam</a></code>

### CurrentTeams?

Type: <code>Array<<a href="https://github.com/darkstormgames/mkcentral-api/wiki/Player.CurrentTeam">Player.CurrentTeam</a>></code>

### DiscordPrivacy?

Type: `string | null`

### DiscordTag?

Type: `string | null`

### FC3DS

Type: `string | null`

### Id
Registry id for the corresponding player

Type: `number`

### IsAdministrator?

Type: `boolean`

### IsBanned?

Type: `boolean | null`

### IsEventAdmin?

Type: `boolean`

### IsEventMod?

Type: `boolean`

### IsGlobalEventAdmin?

Type: `boolean`

### IsGlobalEventMod?

Type: `boolean`

### IsHidden?

Type: `boolean | null`

### IsModerator?

Type: `boolean`

### IsSupporter?

Type: `boolean`

### MKTourFC

Type: `string | null`

### Name
The users name in the registry

Type: `string`

### NNID

Type: `string | null`

### ProfileMessage?

Type: `string`

### ProfilePicture?

Type: `string | null`

### ProfilePictureBorderColor?

Type: `number`

### Region?

Type: `string | null`

### RegisteredDate
The date on which the user has registered in the mkc registry

Type: `Date`

### RegisteredDateHuman
A human-readable string for the registration date

Type: `string`

### Status
Type: `string | null`

### SwitchFC

Type: `string | null`

### TeamRegisteredDate
The date on which the user joined their team

Only available with non-default category filter in Players collection

Type: `Date | null`

### TeamRegisteredDateHuman
A human-readable string for the team joining date

Only available with non-default category filter in Players collection

Type: `string | null`

### UserId
Forum id for the corresponding player

Type: `number`


## Methods

### Load()
Returns: `Promise<void>`

### static Get(playerId: number)
Returns: <code>Promise<<a href="https://github.com/darkstormgames/mkcentral-api/wiki/Player">Player</a>></code>

# Namespace

## Classes

### [CurrentTeam](https://github.com/darkstormgames/mkcentral-api/wiki/Player.CurrentTeam)