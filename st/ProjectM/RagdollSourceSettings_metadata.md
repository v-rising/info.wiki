Type: ProjectM.RagdollSourceSettings:
	Base Class: 
		UnityEngine.ScriptableObject

	Interfaces:
		ProjectM.IConvertAsset

	Field: Force
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Field: InheritDirection
		Type: System.Boolean
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: InheritDirectionWeight
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: AwayFromSource
		Type: System.Boolean
		Offset in Defining Type: 0x24
		Has Default: False

	Field: AwayFromSourceWeight
		Type: System.Single
		Offset in Defining Type: 0x28
		Has Default: False

	Field: TowardsSource
		Type: System.Boolean
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: TowardsSourceWeight
		Type: System.Single
		Offset in Defining Type: 0x30
		Has Default: False

	Field: UseManualDirection
		Type: System.Boolean
		Offset in Defining Type: 0x34
		Has Default: False

	Field: ManualDirection
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x38
		Has Default: False

	Field: ManualDirectionWeight
		Type: System.Single
		Offset in Defining Type: 0x44
		Has Default: False

	Field: _Guid
		Type: System.String
		Offset in Defining Type: 0x48
		Has Default: False

	Method: get_PrefabGuid:
		Accessibility: Public
		Return Type: ProjectM.PrefabGUID
		File Offset 0x04B02790
		Ram Offset 0x184b03390
		Virtual Method Slot: 65535

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B024F0
		Ram Offset 0x184b030f0
		Virtual Method Slot: 4

		Parameter 0:
			Name: dstManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: conversionSystem
			Type: GameObjectConversionSystem
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B02760
		Ram Offset 0x184b03360
		Virtual Method Slot: 65535
