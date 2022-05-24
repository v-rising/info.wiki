Type: ProjectM.ReferencedAssetDependency:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: IsDependingOnPrefab
		Type: System.Boolean
		Offset in Defining Type: 0x0
		Has Default: False

	Field: SourceObject
		Type: UnityEngine.Object
		Offset in Defining Type: 0x8
		Has Default: False

	Field: DependsOn
		Type: UnityEngine.Object
		Offset in Defining Type: 0x10
		Has Default: False

	Field: ReferenceType
		Type: ProjectM.AssetReferenceType
		Offset in Defining Type: 0x18
		Has Default: False

	Field: ConvertToEntity
		Type: ProjectM.ConvertToEntityTarget
		Offset in Defining Type: 0x1C
		Has Default: False

	Method: CreatePrefab:
		Accessibility: Public
		Return Type: ProjectM.ReferencedAssetDependency
		File Offset 0x01210E00
		Ram Offset 0x181211a00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sourceObject
			Type: UnityEngine.Object
			Default Value: 
		Parameter 1:
			Name: dependsOnPrefab
			Type: UnityEngine.GameObject
			Default Value: 
		Parameter 2:
			Name: referenceType
			Type: ProjectM.AssetReferenceType
			Default Value: 
		Parameter 3:
			Name: convertToEntity
			Type: ProjectM.ConvertToEntityTarget
			Default Value: 
	Method: CreateAsset:
		Accessibility: Public
		Return Type: ProjectM.ReferencedAssetDependency
		File Offset 0x01210DA0
		Ram Offset 0x1812119a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sourceObject
			Type: UnityEngine.Object
			Default Value: 
		Parameter 1:
			Name: dependsOnAsset
			Type: UnityEngine.Object
			Default Value: 
		Parameter 2:
			Name: referenceType
			Type: ProjectM.AssetReferenceType
			Default Value: 
		Parameter 3:
			Name: convertToEntity
			Type: ProjectM.ConvertToEntityTarget
			Default Value: 
	Method: .ctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01210E60
		Ram Offset 0x181211a60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sourceObject
			Type: UnityEngine.Object
			Default Value: 
		Parameter 1:
			Name: dependsOn
			Type: UnityEngine.Object
			Default Value: 
		Parameter 2:
			Name: isDependingOnPrefab
			Type: System.Boolean
			Default Value: 
		Parameter 3:
			Name: referenceType
			Type: ProjectM.AssetReferenceType
			Default Value: 
		Parameter 4:
			Name: convertToEntity
			Type: ProjectM.ConvertToEntityTarget
			Default Value: 