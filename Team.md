# Class
## Constructor
```js
new Team(teamData: string | any);
```

## Properties

### Category?
Type: `string`
### Color
Type: `number`
### Description?
Type: `string`
### FoundingDate
Type: `Date`
### FoundingDateHuman
Type: `string`
### Id
Type: `number`
### IsHistorical
Type: `boolean`
### IsShadow
Type: `boolean`
### Logo?
Type: `URL`
### MainLanguage?
Type: `string`
### Name
Type: `string`
### PlayerCount
Type: `number`
### PrimaryTeamId?
Type: `number | null`
### PrimaryTeamName?
Type: `string | null`
### RecruitmentStatus
Type: `string`
### Rosters?
Type: <code><a href="https://github.com/darkstormgames/mkcentral-api/wiki/Team.Rosters">Rosters</a></code>
### SecondaryTeams
Type: `Array<{
  Id: number;
  Name: string;
}>`
### Status
Type: `string`
### Tag
Type: `string`

## Methods

### Load()
Returns: `Promise<void>`

### static Get(teamId: number)
Returns: <code>Promise<<a href="https://github.com/darkstormgames/mkcentral-api/wiki/Team">Team</a>></code>

# Namespace

## Classes

### [Roster](https://github.com/darkstormgames/mkcentral-api/wiki/Team.Roster)
### [Rosters](https://github.com/darkstormgames/mkcentral-api/wiki/Team.Rosters)
### [Member](https://github.com/darkstormgames/mkcentral-api/wiki/Team.Member)
