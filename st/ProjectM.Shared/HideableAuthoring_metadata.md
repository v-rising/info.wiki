Type: ProjectM.HideableAuthoring:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: CopyFromAttachParent
		Type: System.Boolean
		Offset in Defining Type: 0x18
		Has Default: False

	Method: get_TestGroups:
		Accessibility: Public
		Return Type: ProjectM.ContentTesting.TestGroupFlags
		File Offset 0x000CA590
		Ram Offset 0x1800cb190
		Virtual Method Slot: 65535

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0189E0C0
		Ram Offset 0x18189ecc0
		Virtual Method Slot: 6

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: dstManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 2:
			Name: conversionSystem
			Type: GameObjectConversionSystem
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0072EE30
		Ram Offset 0x18072fa30
		Virtual Method Slot: 65535
