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
		File Offset 0x00CCBA00
		Ram Offset 0x180cccc00
		Virtual Method Slot: 65535

	Method: set_GuidHash:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00E10B80
		Ram Offset 0x180e11d80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: get_Guid:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00C74570
		Ram Offset 0x180c75770
		Virtual Method Slot: 65535

	Method: set_Guid:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C75F50
		Ram Offset 0x180c77150
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_IsAbstractBasePrefab:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x05E86C50
		Ram Offset 0x185e87e50
		Virtual Method Slot: 65535

	Method: GetIsAbstractBasePrefabFlag:
		Accessibility: Public
		Return Type: ProjectM.PrefabBoundFlag
		File Offset 0x00C71F40
		Ram Offset 0x180c73140
		Virtual Method Slot: 65535

	Method: get_IsPlaceableInWorld:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x05E86C80
		Ram Offset 0x185e87e80
		Virtual Method Slot: 65535

	Method: GetIsPlaceableInWorld:
		Accessibility: Public
		Return Type: ProjectM.PrefabBoundFlag
		File Offset 0x00C71E20
		Ram Offset 0x180c73020
		Virtual Method Slot: 65535

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05E86750
		Ram Offset 0x185e87950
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
		File Offset 0x05E86B50
		Ram Offset 0x185e87d50
		Virtual Method Slot: 65535

	Method: GetPrefabGUID:
		Accessibility: Public
		Return Type: ProjectM.PrefabGUID
		File Offset 0x00CCBA00
		Ram Offset 0x180cccc00
		Virtual Method Slot: 65535

	Method: Reset:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 65535

	Method: OnAfterDuplicate:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05E86C20
		Ram Offset 0x185e87e20
		Virtual Method Slot: 5

	Method: OnAfterSceneDuplicate:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 6

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A5DD20
		Ram Offset 0x181a5ef20
		Virtual Method Slot: 65535
