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
		File Offset 0x01DBEB40
		Ram Offset 0x181dbfd40
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01DBEBF0
		Ram Offset 0x181dbfdf0
		Virtual Method Slot: 13

	Method: TriggerAutoSave:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DBF060
		Ram Offset 0x181dc0260
		Virtual Method Slot: 65535

		Parameter 0:
			Name: saveConfig
			Type: ProjectM.ServerRuntimeSettings
			Default Value: 
	Method: TriggerSave:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DBF260
		Ram Offset 0x181dc0460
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
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x01DBEA90
		Ram Offset 0x181dbfc90
		Virtual Method Slot: 4
