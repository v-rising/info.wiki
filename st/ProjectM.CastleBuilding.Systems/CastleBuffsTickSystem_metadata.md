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
		File Offset 0x04BDC240
		Ram Offset 0x184bdce40
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04BDC4D0
		Ram Offset 0x184bdd0d0
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04BDC510
		Ram Offset 0x184bdd110
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x0043ACE0
		Ram Offset 0x18043b8e0
		Virtual Method Slot: 4
