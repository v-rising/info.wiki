Type: ProjectM.CastleBuffsTickSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Field: _HealthChangeBarrier
		Type: ProjectM.PostUpdateBarrier
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _ServerBalanceSettings
		Type: SingletonAccessor`1<ProjectM.ServerGameBalanceSettings>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _chunkRange
		Type: ProjectM.ChunkRangeNoWrap
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _Query
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x48
		Has Default: False

	Field: TimeElapsed
		Type: System.Single
		Offset in Defining Type: 0x58
		Has Default: False

	Field: TickTime
		Type: System.Single
		Offset in Defining Type: 0x5C
		Has Default: False

	Field: shouldUpdate
		Type: System.Boolean
		Offset in Defining Type: 0x60
		Has Default: False

	Field: shouldStartOver
		Type: System.Boolean
		Offset in Defining Type: 0x61
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02C98380
		Ram Offset 0x182c99580
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02C98610
		Ram Offset 0x182c99810
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02C98650
		Ram Offset 0x182c99850
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x00C75EE0
		Ram Offset 0x180c770e0
		Virtual Method Slot: 4
