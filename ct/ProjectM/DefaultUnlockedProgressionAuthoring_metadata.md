Type: ProjectM.DefaultUnlockedProgressionAuthoring:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: DefaultUnlockedProgressionAbilities
		Type: System.Collections.Generic.List`1<ProjectM.WeakAssetReference`1<ProjectM.AbilityGroupComponent>>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: DefaultUnlockedProgressionShapeshifts
		Type: System.Collections.Generic.List`1<ProjectM.WeakAssetReference`1<ProjectM.AbilityGroupComponent>>
		Offset in Defining Type: 0x20
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x024215C0
		Ram Offset 0x1824227c0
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
