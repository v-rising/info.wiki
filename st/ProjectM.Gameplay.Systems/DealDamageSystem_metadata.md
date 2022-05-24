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
		File Offset 0x010F2390
		Ram Offset 0x1810f2f90
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x010F24D0
		Ram Offset 0x1810f30d0
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x010F2550
		Ram Offset 0x1810f3150
		Virtual Method Slot: 13

	Method: DealDamage:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x010EE970
		Ram Offset 0x1810ef570
		Virtual Method Slot: 65535

	Method: SetCastleAttacked:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x010F2620
		Ram Offset 0x1810f3220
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
		File Offset 0x010EE5C0
		Ram Offset 0x1810ef1c0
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
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x010F22E0
		Ram Offset 0x1810f2ee0
		Virtual Method Slot: 4
