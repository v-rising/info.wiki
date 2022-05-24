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
		File Offset 0x0110D290
		Ram Offset 0x18110de90
		Virtual Method Slot: 14

		Parameter 0:
			Name: transformIndexingConversion
			Type: ProjectM.StaticTransformIndexConversion
			Default Value: 
	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0110CFE0
		Ram Offset 0x18110dbe0
		Virtual Method Slot: 13

	Method: AddSpawnPosition:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0110CAB0
		Ram Offset 0x18110d6b0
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
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x0043ACE0
		Ram Offset 0x18043b8e0
		Virtual Method Slot: 4
