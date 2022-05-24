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
		File Offset 0x00CFF610
		Ram Offset 0x180d00810
		Virtual Method Slot: 65535

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x033C49A0
		Ram Offset 0x1833c5ba0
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
		File Offset 0x01CB0660
		Ram Offset 0x181cb1860
		Virtual Method Slot: 65535
