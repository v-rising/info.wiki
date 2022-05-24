Type: ProjectM.PrefabCollectionAuthoring:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Nested Types:
		ProjectM.PrefabCollectionAuthoring/PrefabConvertFlags
		ProjectM.PrefabCollectionAuthoring/PrefabData

	Static Field: EditorPrefs_EnableConvertOnDemand
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: EnableConvertOnDemand

	Field: Prefabs
		Type: System.Collections.Generic.List`1<ProjectM.PrefabCollectionAuthoring/PrefabData>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: OtherAssets
		Type: System.Collections.Generic.List`1<UnityEngine.Object>
		Offset in Defining Type: 0x20
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0455FEF0
		Ram Offset 0x184560af0
		Virtual Method Slot: 4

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
	Method: GetDirectConversionFlags:
		Accessibility: Public
		Return Type: ProjectM.PrefabCollectionAuthoring/PrefabConvertFlags
		File Offset 0x000CA590
		Ram Offset 0x1800cb190
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04560070
		Ram Offset 0x184560c70
		Virtual Method Slot: 65535
