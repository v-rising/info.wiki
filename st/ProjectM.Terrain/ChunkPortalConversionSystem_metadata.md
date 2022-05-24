Type: ProjectM.ChunkPortalConversionSystem:
	Base Class: 
		GameObjectConversionSystem

	Interfaces:
		ProjectM.IRegisterStaticTransformTypes

	Nested Types:
		ProjectM.ChunkPortalConversionSystem/<>c__DisplayClass1_0

	Method: ProjectM.IRegisterStaticTransformTypes.RegisterRequiredTypes:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01807D70
		Ram Offset 0x181808970
		Virtual Method Slot: 14

		Parameter 0:
			Name: transformIndexingConversion
			Type: ProjectM.StaticTransformIndexConversion
			Default Value: 
	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01807AC0
		Ram Offset 0x1818086c0
		Virtual Method Slot: 13

	Method: AddPortal:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x018075E0
		Ram Offset 0x1818081e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dstEntityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: portalComponent
			Type: ProjectM.ChunkPortalAuthoring
			Default Value: 
		Parameter 2:
			Name: prefabGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 3:
			Name: transform
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 4:
			Name: targetEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 5:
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
