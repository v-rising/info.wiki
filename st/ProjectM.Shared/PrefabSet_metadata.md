Type: ProjectM.PrefabSet:
	Base Class: 
		UnityEngine.ScriptableObject

	Interfaces:
		ProjectM.IConvertAsset

	Field: _Guid
		Type: System.String
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Prefabs
		Type: ProjectM.WeakAssetReference`1<ProjectM.PrefabGuidComponent>[]
		Offset in Defining Type: 0x20
		Has Default: False

	Field: OtherSets
		Type: ProjectM.PrefabSet[]
		Offset in Defining Type: 0x28
		Has Default: False

	Method: GetPrefabGuid:
		Accessibility: Public
		Return Type: ProjectM.PrefabGUID
		File Offset 0x00FEAEF0
		Ram Offset 0x180febaf0
		Virtual Method Slot: 65535

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01200630
		Ram Offset 0x181201230
		Virtual Method Slot: 4

		Parameter 0:
			Name: dstManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: conversionSystem
			Type: GameObjectConversionSystem
			Default Value: 
	Method: AddPrefabsRecursive:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01200410
		Ram Offset 0x181201010
		Virtual Method Slot: 65535

		Parameter 0:
			Name: prefabSet
			Type: ProjectM.PrefabSet
			Default Value: 
		Parameter 1:
			Name: targetEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: dstManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 3:
			Name: checkedSets
			Type: System.Collections.Generic.HashSet`1<ProjectM.PrefabSet>
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01200830
		Ram Offset 0x181201430
		Virtual Method Slot: 65535
