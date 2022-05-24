Type: ProjectM.ServerRuntimeSettings:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData
		Unity.Entities.ISingletonData

	Nested Types:
		ProjectM.ServerRuntimeSettings/<>c

	Field: ConversionMethod
		Type: ProjectM.PrefabConversionMethod
		Offset in Defining Type: 0x0
		Has Default: False

	Field: SaveDirectoryPath
		Type: Unity.Collections.FixedString512
		Offset in Defining Type: 0x4
		Has Default: False

	Field: SaveToLoad
		Type: System.Nullable`1<Unity.Collections.FixedString512>
		Offset in Defining Type: 0x204
		Has Default: False

	Field: AutoSaveIntervalSeconds
		Type: System.Single
		Offset in Defining Type: 0x408
		Has Default: False

	Field: AutoSaveCount
		Type: System.Int32
		Offset in Defining Type: 0x40C
		Has Default: False

	Field: StartupState
		Type: ProjectM.ServerStartupState
		Offset in Defining Type: 0x410
		Has Default: False

	Field: FirstTimeSpawnSetting
		Type: ProjectM.FirstTimeSpawnServerSetting
		Offset in Defining Type: 0x414
		Has Default: False

	Field: EnablePersistenceDebuggingOnStartup
		Type: System.Boolean
		Offset in Defining Type: 0x418
		Has Default: False

	Field: AutoSave
		Type: System.Boolean
		Offset in Defining Type: 0x419
		Has Default: False

	Field: SaveOnExit
		Type: System.Boolean
		Offset in Defining Type: 0x41A
		Has Default: False

	Field: KeepAliveOnError
		Type: System.Boolean
		Offset in Defining Type: 0x41B
		Has Default: False

	Field: AllowDebugEvents
		Type: System.Boolean
		Offset in Defining Type: 0x41C
		Has Default: False

	Field: AdminOnlyDebugEvents
		Type: System.Boolean
		Offset in Defining Type: 0x41D
		Has Default: False

	Field: EnableDangerousDebugEvents
		Type: System.Boolean
		Offset in Defining Type: 0x41E
		Has Default: False

	Field: EveryoneIsAdmin
		Type: System.Boolean
		Offset in Defining Type: 0x41F
		Has Default: False

	Method: ShouldSave:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00BC4DE0
		Ram Offset 0x180bc59e0
		Virtual Method Slot: 65535

	Method: HadLoadFile:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00BC4DA0
		Ram Offset 0x180bc59a0
		Virtual Method Slot: 65535

	Method: GetSaveFilesInSaveDirectory:
		Accessibility: Public
		Return Type: System.String[]
		File Offset 0x00BC4730
		Ram Offset 0x180bc5330
		Virtual Method Slot: 65535

		Parameter 0:
			Name: serverSavePath
			Type: System.String
			Default Value: 
	Method: GetServersWithSaves:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<ProjectM.SaveFileData>
		File Offset 0x00BC4830
		Ram Offset 0x180bc5430
		Virtual Method Slot: 65535

	Method: GetCombinedFullSavePath:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00BC4650
		Ram Offset 0x180bc5250
		Virtual Method Slot: 65535

		Parameter 0:
			Name: saveName
			Type: System.String
			Default Value: 
	Method: GetCombinedFullSavePath:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00BC46C0
		Ram Offset 0x180bc52c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: saveDirectoryPath
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: saveName
			Type: System.String
			Default Value: 
	Method: TryFindMostRecentSave:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00BC4FF0
		Ram Offset 0x180bc5bf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: saveDirectoryPath
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: mostRecentSave
			Type: System.String
			Default Value: 
	Method: TryFindMostRecentAutoSave:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00BC4DF0
		Ram Offset 0x180bc59f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: saveDirectoryPath
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: autoSaveIndex
			Type: System.Int32
			Default Value: 
	Method: CleanupAutoSaves:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00BC3F00
		Ram Offset 0x180bc4b00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: saveDirectoryPath
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: autoSaveCount
			Type: System.Int32
			Default Value: 
	Method: GetStandardSaveRoot:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00BC4C80
		Ram Offset 0x180bc5880
		Virtual Method Slot: 65535
