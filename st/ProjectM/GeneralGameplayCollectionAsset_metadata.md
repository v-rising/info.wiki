Type: ProjectM.UI.GeneralGameplayCollectionAsset:
	Base Class: 
		UnityEngine.ScriptableObject

	Interfaces:
		ProjectM.IConvertAsset

	Field: LKey_PerformanceInfoMessage
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _Guid
		Type: System.String
		Offset in Defining Type: 0x28
		Has Default: False

	Method: get_GuidHash:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x04904EE0
		Ram Offset 0x184905ae0
		Virtual Method Slot: 65535

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04904D20
		Ram Offset 0x184905920
		Virtual Method Slot: 4

		Parameter 0:
			Name: dstManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: conversionSystem
			Type: GameObjectConversionSystem
			Default Value: 
	Method: GetPrefabGUID:
		Accessibility: Public
		Return Type: ProjectM.PrefabGUID
		File Offset 0x04904EE0
		Ram Offset 0x184905ae0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x007345B0
		Ram Offset 0x1807351b0
		Virtual Method Slot: 65535
