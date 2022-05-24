Type: ProjectM.ServerWorldManager:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Field: _ServerWorld
		Type: ProjectM.CustomWorld
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _GameBootstrap
		Type: ProjectM.GameBootstrap
		Offset in Defining Type: 0x20
		Has Default: False

	Method: get_ServerWorld:
		Accessibility: Public
		Return Type: Unity.Entities.World
		File Offset 0x021251C0
		Ram Offset 0x1821263c0
		Virtual Method Slot: 65535

	Method: InitializeGameBootstrap:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C75F50
		Ram Offset 0x180c77150
		Virtual Method Slot: 65535

		Parameter 0:
			Name: gameBootstrap
			Type: ProjectM.GameBootstrap
			Default Value: 
	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x021251B0
		Ram Offset 0x1821263b0
		Virtual Method Slot: 9

	Method: DestroyServerWorld:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x021250B0
		Ram Offset 0x1821262b0
		Virtual Method Slot: 65535

	Method: BeginCreateServerWorld:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x021244D0
		Ram Offset 0x1821256d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: saveConfiguration
			Type: ProjectM.ServerRuntimeSettings
			Default Value: 
	Method: CreateSaveConfiguration:
		Accessibility: Public
		Return Type: ProjectM.ServerRuntimeSettings
		File Offset 0x02124F60
		Ram Offset 0x182126160
		Virtual Method Slot: 65535

		Parameter 0:
			Name: conversionMethod
			Type: ProjectM.PrefabConversionMethod
			Default Value: 
		Parameter 1:
			Name: saveDirectoryPath
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: saveToLoad
			Type: System.String
			Default Value: 
		Parameter 3:
			Name: debugEventsDisabled
			Type: System.Boolean
			Default Value: 
		Parameter 4:
			Name: adminOnlyDebugEvents
			Type: System.Boolean
			Default Value: 
		Parameter 5:
			Name: enableDangerousDebugEvents
			Type: System.Boolean
			Default Value: 
		Parameter 6:
			Name: everyoneIsAdmin
			Type: System.Boolean
			Default Value: 
		Parameter 7:
			Name: firstTimeSpawnServerSetting
			Type: ProjectM.FirstTimeSpawnServerSetting
			Default Value: 
		Parameter 8:
			Name: enablePersistenceDebuggingingOnStartup
			Type: System.Boolean
			Default Value: 
		Parameter 9:
			Name: keepAliveOnError
			Type: System.Boolean
			Default Value: 
	Method: CreateSaveConfiguration:
		Accessibility: Public
		Return Type: ProjectM.ServerRuntimeSettings
		File Offset 0x02124B10
		Ram Offset 0x182125d10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: conversionMethod
			Type: ProjectM.PrefabConversionMethod
			Default Value: 
		Parameter 1:
			Name: saveDirectoryPath
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: saveToLoad
			Type: System.String
			Default Value: 
		Parameter 3:
			Name: debugEventsDisabled
			Type: System.Boolean
			Default Value: 
		Parameter 4:
			Name: adminOnlyDebugEvents
			Type: System.Boolean
			Default Value: 
		Parameter 5:
			Name: enableDangerousDebugEvents
			Type: System.Boolean
			Default Value: 
		Parameter 6:
			Name: everyoneIsAdmin
			Type: System.Boolean
			Default Value: 
		Parameter 7:
			Name: firstTimeSpawnServerSetting
			Type: ProjectM.FirstTimeSpawnServerSetting
			Default Value: 
		Parameter 8:
			Name: autoSave
			Type: System.Boolean
			Default Value: 
		Parameter 9:
			Name: autoSaveCount
			Type: System.Int32
			Default Value: 
		Parameter 10:
			Name: autoSaveIntervalSeconds
			Type: System.Single
			Default Value: 
		Parameter 11:
			Name: saveOnExit
			Type: System.Boolean
			Default Value: 
		Parameter 12:
			Name: enablePersistenceDebuggingingOnStartup
			Type: System.Boolean
			Default Value: 
		Parameter 13:
			Name: keepAliveOnError
			Type: System.Boolean
			Default Value: 
	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 13

	Method: FinalizeCreateServerWorld:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02125140
		Ram Offset 0x182126340
		Virtual Method Slot: 65535

	Method: AddOrUpdatePhysicsSingleton:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x021243E0
		Ram Offset 0x1821255e0
		Virtual Method Slot: 65535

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
