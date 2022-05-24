Type: ProjectM.PrefabGuidComponent:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity
		ProjectM.IDeepDuplicateCallbackReceiver

	Field: _GuidHash
		Type: System.Int32
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _Guid
		Type: System.String
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _IsAbstractBasePrefab
		Type: ProjectM.PrefabBoundFlag
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _IsPlaceableInWorld
		Type: ProjectM.PrefabBoundFlag
		Offset in Defining Type: 0x30
		Has Default: False

	Field: SkipAttachBuffer
		Type: System.Boolean
		Offset in Defining Type: 0x38
		Has Default: False

	Field: RemoveTransformComponents
		Type: System.Boolean
		Offset in Defining Type: 0x39
		Has Default: False

	Field: Name
		Type: System.String
		Offset in Defining Type: 0x40
		Has Default: False

	Method: get_GuidHash:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x005DA200
		Ram Offset 0x1805dae00
		Virtual Method Slot: 65535

	Method: set_GuidHash:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005DA210
		Ram Offset 0x1805dae10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: get_Guid:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00792F40
		Ram Offset 0x180793b40
		Virtual Method Slot: 65535

	Method: set_Guid:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00879280
		Ram Offset 0x180879e80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_IsAbstractBasePrefab:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04561800
		Ram Offset 0x184562400
		Virtual Method Slot: 65535

	Method: GetIsAbstractBasePrefabFlag:
		Accessibility: Public
		Return Type: ProjectM.PrefabBoundFlag
		File Offset 0x00879260
		Ram Offset 0x180879e60
		Virtual Method Slot: 65535

	Method: get_IsPlaceableInWorld:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04561830
		Ram Offset 0x184562430
		Virtual Method Slot: 65535

	Method: GetIsPlaceableInWorld:
		Accessibility: Public
		Return Type: ProjectM.PrefabBoundFlag
		File Offset 0x004BFA30
		Ram Offset 0x1804c0630
		Virtual Method Slot: 65535

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04561300
		Ram Offset 0x184561f00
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
	Method: IsSpawnable:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04561700
		Ram Offset 0x184562300
		Virtual Method Slot: 65535

	Method: GetPrefabGUID:
		Accessibility: Public
		Return Type: ProjectM.PrefabGUID
		File Offset 0x005DA200
		Ram Offset 0x1805dae00
		Virtual Method Slot: 65535

	Method: Reset:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 65535

	Method: OnAfterDuplicate:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x045617D0
		Ram Offset 0x1845623d0
		Virtual Method Slot: 5

	Method: OnAfterSceneDuplicate:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 6

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005D5830
		Ram Offset 0x1805d6430
		Virtual Method Slot: 65535
