Type: ProjectM.TriggerPersistenceSaveSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Field: _TerrainManager
		Type: ProjectM.Terrain.TerrainManager
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _LastSaveTime
		Type: System.Double
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _SaveCounter
		Type: System.Int32
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _SaveInitialized
		Type: System.Boolean
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: _SingletonEntityQuery_ServerRuntimeSettings_31
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x30
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04782D40
		Ram Offset 0x184783940
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04782DF0
		Ram Offset 0x1847839f0
		Virtual Method Slot: 13

	Method: TriggerAutoSave:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04783260
		Ram Offset 0x184783e60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: saveConfig
			Type: ProjectM.ServerRuntimeSettings
			Default Value: 
	Method: TriggerSave:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04783460
		Ram Offset 0x184784060
		Virtual Method Slot: 65535

		Parameter 0:
			Name: reason
			Type: ProjectM.SaveReason
			Default Value: 
		Parameter 1:
			Name: saveName
			Type: Unity.Collections.FixedString128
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
		File Offset 0x04782C90
		Ram Offset 0x184783890
		Virtual Method Slot: 4
