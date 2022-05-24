Type: ProjectM.UI.DebugViewBinderSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.UI.DebugViewBinderSystem/ServerWorldAccess

	Field: _EnabledDebugModes
		Type: ProjectM.UI.DebugViewCategory
		Offset in Defining Type: 0x18
		Has Default: False

	Field: DebugViewData
		Type: ProjectM.UI.DebugViewData
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _AllClientEntitiesDisabled
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xF0
		Has Default: False

	Field: _AllClientEntitiesEnabled
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x100
		Has Default: False

	Field: _AllClientUsers
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x110
		Has Default: False

	Field: _AllClientNetworkedEntities
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x120
		Has Default: False

	Field: _ClientTerrainManager
		Type: ProjectM.Terrain.TerrainManager
		Offset in Defining Type: 0x130
		Has Default: False

	Field: _ServerData
		Type: ProjectM.UI.DebugViewBinderSystem/ServerWorldAccess
		Offset in Defining Type: 0x138
		Has Default: False

	Field: _FpsCounter
		Type: System.Int32
		Offset in Defining Type: 0x140
		Has Default: False

	Field: _NextFpsTime
		Type: System.Double
		Offset in Defining Type: 0x148
		Has Default: False

	Field: _LastClientNetworkStatsTime
		Type: System.Double
		Offset in Defining Type: 0x150
		Has Default: False

	Field: _LastServerNetworkStatsTime
		Type: System.Double
		Offset in Defining Type: 0x158
		Has Default: False

	Field: _SingletonEntityQuery_ClientReplayPlayerEnabled_25
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x160
		Has Default: False

	Field: _SingletonEntityQuery_ClientReplayRecorderEnabled_26
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x170
		Has Default: False

	Field: _SingletonEntityQuery_LocalControlled_27
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x180
		Has Default: False

	Method: get_EnabledDebugModes:
		Accessibility: Public
		Return Type: ProjectM.UI.DebugViewCategory
		File Offset 0x005DA200
		Ram Offset 0x1805dae00
		Virtual Method Slot: 65535

	Method: set_EnabledDebugModes:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005DA210
		Ram Offset 0x1805dae10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.UI.DebugViewCategory
			Default Value: 
	Method: get_LastEnabledDebugViewModes:
		Accessibility: Public
		Return Type: ProjectM.UI.DebugViewCategory
		File Offset 0x000CA6D0
		Ram Offset 0x1800cb2d0
		Virtual Method Slot: 65535

	Method: set_LastEnabledDebugViewModes:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.UI.DebugViewCategory
			Default Value: 
	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01430890
		Ram Offset 0x181431490
		Virtual Method Slot: 5

	Method: UpdateServerWorld:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x014319E0
		Ram Offset 0x1814325e0
		Virtual Method Slot: 65535

	Method: IsModeEnabled:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x014306F0
		Ram Offset 0x1814312f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: mode
			Type: ProjectM.UI.DebugViewCategory
			Default Value: 
	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01430B70
		Ram Offset 0x181431770
		Virtual Method Slot: 13

	Method: GetArchetypeCount:
		Accessibility: Private
		Return Type: System.Nullable`1<System.Int32>
		File Offset 0x01430180
		Ram Offset 0x181430d80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: serverWorld
			Type: Unity.Entities.World
			Default Value: 
	Method: GetChunksLoadedInfo:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01430270
		Ram Offset 0x181430e70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: world
			Type: Unity.Entities.World
			Default Value: 
		Parameter 1:
			Name: numOfLoaded
			Type: System.Nullable`1<System.Int32>
			Default Value: 
		Parameter 2:
			Name: numOfRequested
			Type: System.Nullable`1<System.Int32>
			Default Value: 
		Parameter 3:
			Name: totalChunks
			Type: System.Nullable`1<System.Int32>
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
		File Offset 0x01430700
		Ram Offset 0x181431300
		Virtual Method Slot: 4
