Type: ProjectM.SalvageableComponent:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: OverridedSalvageResult
		Type: ProjectM.SharedItemRequirementAsset
		Offset in Defining Type: 0x18
		Has Default: False

	Field: SalvageFactor
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: SalvageTimer
		Type: System.Single
		Offset in Defining Type: 0x24
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04BF1B30
		Ram Offset 0x184bf2730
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
		File Offset 0x04BF1D10
		Ram Offset 0x184bf2910
		Virtual Method Slot: 65535
