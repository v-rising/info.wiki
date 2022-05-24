Type: ProjectM.MipMapLevelSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.MipMapLevelSystem/<>c__DisplayClass5_0
		ProjectM.MipMapLevelSystem/ProjectM.<>c__DisplayClass_SetMipMapLevel_LambdaJob0

	Field: _TexturePropertyNames
		Type: System.Collections.Generic.List`1<System.String>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: <>SetMipMapLevel_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x20
		Has Default: False

	Field: <>SetMipMapLevel_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x30
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04C2EB60
		Ram Offset 0x184c2f760
		Virtual Method Slot: 5

	Method: TextureStreamingEnabled:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04C2F140
		Ram Offset 0x184c2fd40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: enabled
			Type: System.Boolean
			Default Value: 
	Method: TextureStreamingMaxLevelReduction:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04C2F150
		Ram Offset 0x184c2fd50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: maxLevelReduction
			Type: System.Int32
			Default Value: 
	Method: TextureStreamingMemoryBudget:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04C2F160
		Ram Offset 0x184c2fd60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: budget
			Type: System.Single
			Default Value: 
	Method: SetMipMapLevel:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04C2EF50
		Ram Offset 0x184c2fb50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: level
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: minimumLevel
			Type: System.Int32
			Default Value: 
	Method: UpdateMipMapLevel:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04C2F2D0
		Ram Offset 0x184c2fed0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: level
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: minimumLevel
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: texture
			Type: UnityEngine.Texture
			Default Value: 
		Parameter 3:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 4:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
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
		File Offset 0x04C2E960
		Ram Offset 0x184c2f560
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForSetMipMapLevel_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04C2F170
		Ram Offset 0x184c2fd70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 