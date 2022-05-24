Type: SteamRichPresenceSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Static Field: _TimeBetweenRichPresenceUpdates
		Type: System.Double
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 5

	Static Field: _SteamDisplayMinTime
		Type: System.Double
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 30

	Field: _SteamPlatformSystem
		Type: ProjectM.Auth.SteamPlatformSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _NextRichPresenceUpdateTime
		Type: System.Double
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _CachedTeamsChecked
		Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _ClientBootstrapSystem
		Type: ProjectM.ClientBootstrapSystem
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _TileModelSpatialLookupMap
		Type: ProjectM.Tiles.TileModelSpatialLookupMap
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _LastValidSteamDisplay
		Type: System.String
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _NextSteamDisplayUpdate
		Type: System.Double
		Offset in Defining Type: 0x50
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04BA52A0
		Ram Offset 0x184ba5ea0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04BA5340
		Ram Offset 0x184ba5f40
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04BA5380
		Ram Offset 0x184ba5f80
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04BA6A60
		Ram Offset 0x184ba7660
		Virtual Method Slot: 65535

	Method: <OnUpdate>g__GetInBaseKey|11_0:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x04BA6500
		Ram Offset 0x184ba7100
		Virtual Method Slot: 65535

		Parameter 0:
			Name: world
			Type: Unity.Entities.World
			Default Value: 
		Parameter 1:
			Name: position
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 2:
			Name: teamChecker
			Type: ProjectM.TeamCheckerMain
			Default Value: 
		Parameter 3:
			Name: team
			Type: ProjectM.Team
			Default Value: 
	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x0043ACE0
		Ram Offset 0x18043b8e0
		Virtual Method Slot: 4
