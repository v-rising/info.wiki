Type: ProjectM.NetherSpawnPositionConversionSystem:
	Base Class: 
		GameObjectConversionSystem

	Interfaces:
		ProjectM.IRegisterStaticTransformTypes

	Nested Types:
		ProjectM.NetherSpawnPositionConversionSystem/<>c__DisplayClass1_0

	Method: ProjectM.IRegisterStaticTransformTypes.RegisterRequiredTypes:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02A1E730
		Ram Offset 0x182a1f930
		Virtual Method Slot: 14

		Parameter 0:
			Name: transformIndexingConversion
			Type: ProjectM.StaticTransformIndexConversion
			Default Value: 
	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02A1E480
		Ram Offset 0x182a1f680
		Virtual Method Slot: 13

	Method: AddSpawnPosition:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02A1DF50
		Ram Offset 0x182a1f150
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dstEntityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: prefabGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 2:
			Name: transform
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 3:
			Name: targetEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 4:
			Name: transformIndex
			Type: ProjectM.StaticTransformIndex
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
		File Offset 0x00C75EE0
		Ram Offset 0x180c770e0
		Virtual Method Slot: 4
