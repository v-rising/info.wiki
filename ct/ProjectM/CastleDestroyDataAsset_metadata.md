Type: ProjectM.CastleDestroyDataAsset:
	Base Class: 
		UnityEngine.ScriptableObject

	Interfaces:
		ProjectM.IConvertAsset

	Nested Types:
		ProjectM.CastleDestroyDataAsset/CastleDestroyRequirement

	Field: ItemCost
		Type: System.Collections.Generic.List`1<ProjectM.CastleDestroyDataAsset/CastleDestroyRequirement>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: SharedItemCost
		Type: System.Collections.Generic.List`1<ProjectM.SharedItemRequirementAsset>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: CastleDestroyLevel
		Type: System.Int32
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _Guid
		Type: System.String
		Offset in Defining Type: 0x30
		Has Default: False

	Method: get_GuidHash:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00FF7350
		Ram Offset 0x180ff8550
		Virtual Method Slot: 65535

	Method: GetPrefabGUID:
		Accessibility: Public
		Return Type: ProjectM.PrefabGUID
		File Offset 0x00FF7350
		Ram Offset 0x180ff8550
		Virtual Method Slot: 65535

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x023D78A0
		Ram Offset 0x1823d8aa0
		Virtual Method Slot: 4

		Parameter 0:
			Name: dstManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: conversionSystem
			Type: GameObjectConversionSystem
			Default Value: 
	Method: OnBeforeSerialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 65535

	Method: OnAfterDeserialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01365130
		Ram Offset 0x181366330
		Virtual Method Slot: 65535
