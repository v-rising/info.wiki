Type: ProjectM.Presentation.CalculateVisionSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Presentation.CalculateVisionSystem/VisionData
		ProjectM.Presentation.CalculateVisionSystem/LosData
		ProjectM.Presentation.CalculateVisionSystem/CalculateVisionJob
		ProjectM.Presentation.CalculateVisionSystem/<>c__DisplayClass12_0
		ProjectM.Presentation.CalculateVisionSystem/ProjectM.Presentation.<>c__DisplayClass_CopyData

	Field: _TerrainManager
		Type: ProjectM.Terrain.TerrainManager
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _Settings
		Type: ProjectM.LineOfSightVisionSettings
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _VisionArray
		Type: Unity.Collections.NativeArray`1<ProjectM.Presentation.CalculateVisionSystem/LosData>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _TextureArray
		Type: Unity.Collections.NativeArray`1<System.Byte>
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _VisionData
		Type: ProjectM.Presentation.CalculateVisionSystem/VisionData
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _JobHandle
		Type: Unity.Jobs.JobHandle
		Offset in Defining Type: 0x70
		Has Default: False

	Field: _SingletonEntityQuery_LocalControlled_9
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x80
		Has Default: False

	Method: GetVisionDataAsync:
		Accessibility: Public
		Return Type: ProjectM.Presentation.CalculateVisionSystem/VisionData
		File Offset 0x02D4F940
		Ram Offset 0x182d50b40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: jobHandle
			Type: Unity.Jobs.JobHandle
			Default Value: 
	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02D4FA20
		Ram Offset 0x182d50c20
		Virtual Method Slot: 5

	Method: OnStopRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02D4FC30
		Ram Offset 0x182d50e30
		Virtual Method Slot: 7

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02D4FBD0
		Ram Offset 0x182d50dd0
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02D4FC50
		Ram Offset 0x182d50e50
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
		File Offset 0x02D4F970
		Ram Offset 0x182d50b70
		Virtual Method Slot: 4
