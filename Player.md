# Player

## Constructor
```js
new Player(playerData);
```
|&nbsp; &nbsp; Parameter &nbsp; &nbsp;|&nbsp; &nbsp; Types &nbsp; &nbsp;|&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Description &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; |
|:---:|:---:|:---:|
|playerData|string \| any|Data fetched from the API in either string or JSON-parsed format|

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

Type: `Player.CurrentTeam`

### CurrentTeams?

Type: `Array<Player.CurrentTeam>`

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

## Load()
Returns: `Promise<void>`

## static Get(playerId: number)
Returns: `Promise<Player>`