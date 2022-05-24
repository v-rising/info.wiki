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
		File Offset 0x00CCBA00
		Ram Offset 0x180cccc00
		Virtual Method Slot: 65535

	Method: set_EnabledDebugModes:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00E10B80
		Ram Offset 0x180e11d80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.UI.DebugViewCategory
			Default Value: 
	Method: get_LastEnabledDebugViewModes:
		Accessibility: Public
		Return Type: ProjectM.UI.DebugViewCategory
		File Offset 0x00D123C0
		Ram Offset 0x180d135c0
		Virtual Method Slot: 65535

	Method: set_LastEnabledDebugViewModes:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.UI.DebugViewCategory
			Default Value: 
	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02DA4A20
		Ram Offset 0x182da5c20
		Virtual Method Slot: 5

	Method: UpdateServerWorld:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02DA5B70
		Ram Offset 0x182da6d70
		Virtual Method Slot: 65535

	Method: IsModeEnabled:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02DA4880
		Ram Offset 0x182da5a80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: mode
			Type: ProjectM.UI.DebugViewCategory
			Default Value: 
	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02DA4D00
		Ram Offset 0x182da5f00
		Virtual Method Slot: 13

	Method: GetArchetypeCount:
		Accessibility: Private
		Return Type: System.Nullable`1<System.Int32>
		File Offset 0x02DA4310
		Ram Offset 0x182da5510
		Virtual Method Slot: 65535

		Parameter 0:
			Name: serverWorld
			Type: Unity.Entities.World
			Default Value: 
	Method: GetChunksLoadedInfo:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02DA4400
		Ram Offset 0x182da5600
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
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x02DA4890
		Ram Offset 0x182da5a90
		Virtual Method Slot: 4
