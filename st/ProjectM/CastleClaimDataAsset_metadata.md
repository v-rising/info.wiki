Type: ProjectM.CastleClaimDataAsset:
	Base Class: 
		UnityEngine.ScriptableObject

	Interfaces:
		ProjectM.IConvertAsset

	Nested Types:
		ProjectM.CastleClaimDataAsset/CastleClaimRequirement

	Field: ItemCost
		Type: System.Collections.Generic.List`1<ProjectM.CastleClaimDataAsset/CastleClaimRequirement>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: SharedItemCost
		Type: System.Collections.Generic.List`1<ProjectM.SharedItemRequirementAsset>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: CastleClaimLevel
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
		File Offset 0x0243E3D0
		Ram Offset 0x18243efd0
		Virtual Method Slot: 65535

	Method: GetPrefabGUID:
		Accessibility: Public
		Return Type: ProjectM.PrefabGUID
		File Offset 0x0243E3D0
		Ram Offset 0x18243efd0
		Virtual Method Slot: 65535

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049A6C20
		Ram Offset 0x1849a7820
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
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 65535

	Method: OnAfterDeserialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x007345B0
		Ram Offset 0x1807351b0
		Virtual Method Slot: 65535
