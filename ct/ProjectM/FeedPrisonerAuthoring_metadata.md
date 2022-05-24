Type: ProjectM.FeedPrisonerAuthoring:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: RecoverHealth_Min
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Field: RecoverHealth_Max
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: RecoverMisery_Min
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: RecoverMisery_Max
		Type: System.Single
		Offset in Defining Type: 0x24
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0225DEF0
		Ram Offset 0x18225f0f0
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
