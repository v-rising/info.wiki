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
		File Offset 0x048CBF60
		Ram Offset 0x1848ccb60
		Virtual Method Slot: 65535

	Method: InitializeGameBootstrap:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00879280
		Ram Offset 0x180879e80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: gameBootstrap
			Type: ProjectM.GameBootstrap
			Default Value: 
	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x048CBF50
		Ram Offset 0x1848ccb50
		Virtual Method Slot: 9

	Method: DestroyServerWorld:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048CBE50
		Ram Offset 0x1848cca50
		Virtual Method Slot: 65535

	Method: BeginCreateServerWorld:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048CB270
		Ram Offset 0x1848cbe70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: saveConfiguration
			Type: ProjectM.ServerRuntimeSettings
			Default Value: 
	Method: CreateSaveConfiguration:
		Accessibility: Public
		Return Type: ProjectM.ServerRuntimeSettings
		File Offset 0x048CBD00
		Ram Offset 0x1848cc900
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
		File Offset 0x048CB8B0
		Ram Offset 0x1848cc4b0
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
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 13

	Method: FinalizeCreateServerWorld:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048CBEE0
		Ram Offset 0x1848ccae0
		Virtual Method Slot: 65535

	Method: AddOrUpdatePhysicsSingleton:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048CB180
		Ram Offset 0x1848cbd80
		Virtual Method Slot: 65535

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
