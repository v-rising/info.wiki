Type: ProjectM.DealDamageToPrisonerAuthoring:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: DealPercentualDamage_Min
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Field: DealPercentualDamage_Max
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: DealPercentualTorture_Min
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: DealPercentualTorture_Max
		Type: System.Single
		Offset in Defining Type: 0x24
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02AE6E60
		Ram Offset 0x182ae8060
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
