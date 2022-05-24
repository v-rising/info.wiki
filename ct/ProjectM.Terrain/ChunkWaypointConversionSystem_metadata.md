Type: ProjectM.ChunkWaypointConversionSystem:
	Base Class: 
		GameObjectConversionSystem

	Interfaces:
		ProjectM.IRegisterStaticTransformTypes

	Nested Types:
		ProjectM.ChunkWaypointConversionSystem/<>c__DisplayClass1_0

	Method: ProjectM.IRegisterStaticTransformTypes.RegisterRequiredTypes:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x032D8FF0
		Ram Offset 0x1832da1f0
		Virtual Method Slot: 14

		Parameter 0:
			Name: transformIndexingConversion
			Type: ProjectM.StaticTransformIndexConversion
			Default Value: 
	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x032D8D40
		Ram Offset 0x1832d9f40
		Virtual Method Slot: 13

	Method: AddWaypoint:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x032D8AB0
		Ram Offset 0x1832d9cb0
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
