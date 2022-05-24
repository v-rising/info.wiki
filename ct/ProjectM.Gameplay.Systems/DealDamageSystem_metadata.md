Type: ProjectM.Gameplay.Systems.DealDamageSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Static Field: CASTLE_ATTACKED_FREQUENCY
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 15

	Field: _Query
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _ServerDebugSettings
		Type: SingletonAccessor`1<ProjectM.SyncedServerDebugSettings>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _ServerBalanceSettings
		Type: SingletonAccessor`1<ProjectM.ServerGameBalanceSettings>
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _CachedTeamsChecked
		Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _SingletonEntityQuery_ServerTime_19
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x58
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02954230
		Ram Offset 0x182955430
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02954370
		Ram Offset 0x182955570
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x029543F0
		Ram Offset 0x1829555f0
		Virtual Method Slot: 13

	Method: DealDamage:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02950810
		Ram Offset 0x182951a10
		Virtual Method Slot: 65535

	Method: SetCastleAttacked:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x029544C0
		Ram Offset 0x1829556c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: structure
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: serverTime
			Type: System.Double
			Default Value: 
		Parameter 2:
			Name: gameBalanceSetting
			Type: ProjectM.ServerGameBalanceSettings
			Default Value: 
	Method: AnnounceCastleAttack:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02950460
		Ram Offset 0x182951660
		Virtual Method Slot: 65535

		Parameter 0:
			Name: structure
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: serverTime
			Type: System.Double
			Default Value: 
		Parameter 2:
			Name: teamChecker
			Type: ProjectM.TeamCheckerMain
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x02954180
		Ram Offset 0x182955380
		Virtual Method Slot: 4
